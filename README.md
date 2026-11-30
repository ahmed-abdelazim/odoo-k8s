# Odoo on single-node k3s

This repository starts with one Odoo 19 instance and PostgreSQL 16 on the existing k3s node. It reuses k3s' Traefik ingress and `local-path` storage class. It is a minimum viable deployment, not a highly available production architecture.

## What is included

- `k8s/app.yaml`: Odoo, PostgreSQL, services, persistent volumes, and ingress for `erp.acwad.online`.
- `k8s/namespace.yaml`: the `odoo` namespace (install once).
- `k8s/deployer-rbac.yaml`: namespace-scoped identity for GitHub Actions.
- `k8s/letsencrypt-staging.yaml` and `k8s/letsencrypt-production.yaml`: cert-manager issuers.
- `.github/workflows/deploy-odoo.yml`: manually triggered deployment.

The Odoo and PostgreSQL images are pinned by digest. Review and deliberately update those digests when applying image/security updates.

## Prerequisites

1. `erp.acwad.online` must resolve publicly to the k3s node's public IP.
2. Inbound TCP ports 80 and 443 must reach Traefik on that node. Let's Encrypt HTTP-01 validation uses port 80.
3. Confirm the cluster has the `local-path` StorageClass and the Traefik IngressClass:

   ```sh
   kubectl get storageclass local-path
   kubectl get ingressclass traefik
   ```

4. Allow enough node memory for k3s, PostgreSQL, and Odoo. The initial resource requests are about 1 GiB combined; the container limits total 3 GiB. Adjust them in `k8s/app.yaml` to fit the host.
5. These PVCs are local to this one node. They do not provide node-level resilience. Back up both the PostgreSQL database and Odoo filestore off-node, and test restores before storing business data.

## First-time cluster setup

Run these commands from a trusted machine with an administrator kubeconfig. Do not put that administrator kubeconfig in GitHub.

### 1. Create the namespace and deployment identity

```sh
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployer-rbac.yaml
```

The GitHub identity can manage the Odoo app resources and runtime Secret only in the `odoo` namespace. It cannot create cluster-scoped resources or namespaces.

### 2. Install cert-manager

The manifest below pins cert-manager to v1.21.3 and installs its CRDs:

```sh
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.3/cert-manager.yaml
kubectl -n cert-manager rollout status deploy/cert-manager --timeout=5m
kubectl -n cert-manager rollout status deploy/cert-manager-webhook --timeout=5m
kubectl -n cert-manager rollout status deploy/cert-manager-cainjector --timeout=5m
```

Check that this cert-manager release supports the Kubernetes version reported by `kubectl version` before installing it.

Install both issuers:

```sh
kubectl apply -f k8s/letsencrypt-staging.yaml
kubectl apply -f k8s/letsencrypt-production.yaml
kubectl get clusterissuer
```

The app ingress initially uses `letsencrypt-staging` so DNS and HTTP-01 can be tested without production rate limits. Staging certificates are not browser-trusted.

### 3. Add GitHub environment secrets

Create the `production` environment and restrict it to `main` using GitHub CLI. The authenticated account needs repository administration/write access; if the Codespaces `GITHUB_TOKEN` gets a 403, authenticate `gh` as a user with that access (do not share the token):

```sh
unset GH_TOKEN GITHUB_TOKEN
gh auth login --hostname github.com --web --scopes repo
gh api --method PUT repos/ahmed-abdelazim/odoo-k8s/environments/production --input - <<'JSON'
{
  "deployment_branch_policy": {
    "protected_branches": false,
    "custom_branch_policies": true
  }
}
JSON
gh api --method POST repos/ahmed-abdelazim/odoo-k8s/environments/production/deployment-branch-policies \
  -f name=main
```

Configure required reviewers in repository settings if desired. Then add:

- `POSTGRES_PASSWORD`: 64 hexadecimal characters.
- `ODOO_ADMIN_PASSWORD`: 64 hexadecimal characters. This is the Odoo database-manager master password, not the Odoo user's login password.
- `KUBE_CONFIG`: a kubeconfig for the namespace-scoped `github-deployer` ServiceAccount, not the k3s administrator.

Generate each application password on a trusted machine with `openssl rand -hex 32`. Never commit these values or print them in CI logs. Kubernetes Secrets are still stored in the cluster; enable k3s secrets encryption-at-rest and protect cluster backups appropriately.

### 4. Create a restricted kubeconfig for GitHub Actions

GitHub-hosted runners must be able to reach the Kubernetes API at port 6443, and the API certificate must be valid for the server name in the kubeconfig. Do not expose port 6443 to the whole internet. Prefer a trusted self-hosted runner or private VPN/network path; otherwise apply a restrictive firewall policy.

On the trusted machine that already has an administrator kubeconfig, choose an API hostname/IP reachable from the runner and present in the API server certificate. Extract the cluster CA, then build a fresh kubeconfig containing only the deployer token:

```sh
set -euo pipefail
umask 077
tmpdir="$(mktemp -d)"
trap 'rm -f "$tmpdir/cluster-ca.crt" "$tmpdir/kubeconfig"; rmdir "$tmpdir"' EXIT

kubectl config view --raw --minify --flatten \
  -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' |
  base64 --decode > "$tmpdir/cluster-ca.crt"

kubectl config set-cluster odoo-k3s \
  --server=https://<api-hostname-or-ip>:6443 \
  --certificate-authority="$tmpdir/cluster-ca.crt" \
  --embed-certs=true \
  --kubeconfig="$tmpdir/kubeconfig"

token="$(kubectl -n odoo create token github-deployer --duration=720h)"
kubectl config set-credentials github-deployer --token="$token" \
  --kubeconfig="$tmpdir/kubeconfig"
unset token

kubectl config set-context github-deployer \
  --cluster=odoo-k3s \
  --user=github-deployer \
  --namespace=odoo \
  --kubeconfig="$tmpdir/kubeconfig"
kubectl config use-context github-deployer --kubeconfig="$tmpdir/kubeconfig"

kubectl --kubeconfig="$tmpdir/kubeconfig" auth whoami
kubectl --kubeconfig="$tmpdir/kubeconfig" auth can-i create secrets -n odoo
kubectl --kubeconfig="$tmpdir/kubeconfig" config view --minify -o jsonpath='{.clusters[0].cluster.server}'; echo
kubectl --kubeconfig="$tmpdir/kubeconfig" config view --raw --minify \
  -o jsonpath='{.users[0].user.token}' | wc -c
```

These checks should show the `github-deployer` ServiceAccount, `yes`, a runner-reachable API URL, and a nonzero token length. Run them with the SSH tunnel open. Before closing this terminal (the `EXIT` trap removes the temporary kubeconfig), upload it directly with GitHub CLI. Create the `production` environment in repository settings first, and authenticate `gh` if needed:

```sh
unset GH_TOKEN GITHUB_TOKEN
gh secret set KUBE_CONFIG --env production --repo ahmed-abdelazim/odoo-k8s < "$tmpdir/kubeconfig"
gh secret list --env production --repo ahmed-abdelazim/odoo-k8s
```

The list command confirms the secret name without displaying its value. The token is time-limited (30 days); refresh the secret before it expires. If the certificate does not include the chosen host, use a VPN/SSH tunnel or configure a proper API TLS SAN rather than disabling certificate validation.

Important: the `ubuntu-latest` GitHub-hosted runner must be able to reach the API server address in this kubeconfig. A kubeconfig pointing to `127.0.0.1` through a Codespace SSH tunnel works for `kubectl` in that Codespace, but will not work in a separate GitHub-hosted runner. Use a secured network path available to the runner or deploy manually from the Codespace instead.

### 5. Deploy and create the first Odoo database

In GitHub, run **Actions → Deploy Odoo → Run workflow**. The workflow creates/updates the runtime Secret without writing credentials to the repository, applies the app resources, and waits for PostgreSQL and Odoo rollouts.

Check cert-manager and ingress while the staging issuer is active:

```sh
kubectl -n odoo get pods,pvc,ingress,certificate
kubectl -n odoo describe certificate erp-acwad-online-tls
kubectl -n odoo get challenges
kubectl -n odoo wait --for=condition=Ready certificate/erp-acwad-online-tls --timeout=10m
```

Verify that staging issuance and routing work, but do not enter credentials while the browser shows the untrusted staging certificate.

After staging issuance and routing work, edit the ingress annotation in `k8s/app.yaml`:

```yaml
cert-manager.io/cluster-issuer: letsencrypt-production
```

Commit that change and run the workflow again. Verify the production certificate is Ready before opening the site and entering credentials:

```sh
kubectl -n odoo wait --for=condition=Ready certificate/erp-acwad-online-tls --timeout=10m
```

Use the master password (`ODOO_ADMIN_PASSWORD`) to create a database named `odoo`; choose a separate strong password for the Odoo administrator user.

## Getting a kubeconfig for personal administration

On the k3s server, the administrator kubeconfig is `/etc/rancher/k3s/k3s.yaml`:

```sh
sudo cat /etc/rancher/k3s/k3s.yaml
```

It grants cluster-admin access. Keep it private and never store it in the repository or GitHub Actions. For a trusted local workstation, copy it with restrictive permissions:

```sh
mkdir -p ~/.kube
chmod 700 ~/.kube
scp root@<node-ip>:/etc/rancher/k3s/k3s.yaml ~/.kube/k3s.yaml
chmod 600 ~/.kube/k3s.yaml
```

The default server address in that file is `https://127.0.0.1:6443`. The safest simple remote-admin option is an SSH tunnel, leaving that address unchanged:

```sh
ssh -N -L 6443:127.0.0.1:6443 root@<node-ip>
```

Keep the tunnel open in one terminal and use `KUBECONFIG=~/.kube/k3s.yaml kubectl ...` in another. If you change the kubeconfig server address to a remote IP/DNS name, that name must be included in the API server certificate's TLS SAN; do not use `insecure-skip-tls-verify`.

## Recommended upgrade order

1. **Minimum Odoo + PostgreSQL + Traefik + cert-manager** (this repository).
2. **Off-node backups and restore testing**, then monitoring/alerting. A single-node local-path volume is a single point of failure.
3. **Argo CD** for GitOps after the first manual deployment is stable. Keep credentials encrypted in Git with Sealed Secrets (or another supported encrypted-secret workflow); do not store plaintext application secrets in manifests or expect Argo CD to read GitHub Actions secrets directly.
4. **Istio only if there is a specific service-mesh requirement.** It is not needed for this single Odoo service. Decide how to handle ingress before adding it; avoid having Traefik and Istio compete for the same traffic.

## Operations and limitations

- Updating the Secret does not rotate the PostgreSQL user's password inside an already initialized database. Rotate it deliberately in PostgreSQL and Odoo config together.
- The workflow restarts Odoo on deployments so it reloads its mounted configuration. Expect brief downtime; this one-replica deployment is not highly available.
- Back up the database and `/var/lib/odoo/filestore` together and store the backups off-node. Stop writes or use a consistent backup procedure, and regularly test a restore.
- The database manager is initially available so the first database can be created. After setup, restrict database-manager access and review Odoo's production hardening guidance.
