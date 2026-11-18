# AGENTS.md

Guidance for AI coding agents (and humans) working in this repository.

## Project overview

`k8s-deep-dive` is a hands-on learning repo for Kubernetes on local clusters.
It contains plain YAML manifests and setup guides — there is no application
code, build system, or test suite.

```
.
├── kind/                       # KIND (Kubernetes in Docker) cluster + example manifests
│   ├── README.md               # Cluster setup, dashboard, teardown guide
│   ├── installer.sh            # Installs Docker, kind, kubectl (Ubuntu/Debian)
│   ├── kind-config.yml         # 1 control-plane + 3 workers, ports 8080/8443 mapped
│   ├── namespace.yml           # `nginx` namespace used by the examples
│   ├── pod.yml, replicasets.yml, deployment.yml, deployment-wo-pvc.yaml, daemonsets.yml
│   ├── service.yml, ingress.yml
│   ├── persistentVolume.yml, persistentVolumeClaim.yml
│   └── dashboard-admin-user.yml
└── minikube/
    └── minikube_installer.md   # Minikube install guide for Ubuntu
```

## Environment

- Target OS for install scripts/guides: **Ubuntu** (amd64; kind also arm64).
- Cluster name used throughout: `bongodev-cluster` (kubectl context `kind-bongodev-cluster`).
- Node image: `kindest/node:v1.33.1`. Keep all nodes in `kind-config.yml` on the same version.
- Example workloads live in the `nginx` namespace.

## Common commands

```bash
# Create / delete the KIND cluster (run from kind/)
kind create cluster --config=kind-config.yml --name=bongodev-cluster
kind delete cluster --name bongodev-cluster

# Apply examples (namespace first)
kubectl apply -f namespace.yml
kubectl apply -f deployment.yml -f service.yml

# Validate a manifest without touching the cluster
kubectl apply --dry-run=client -f <file>.yml
kubectl apply --dry-run=server -f <file>.yml   # needs a running cluster

# Minikube
minikube start --driver=docker
minikube status
minikube stop && minikube delete
```

## Manifest standards

- **One resource per file**, named after the kind in camelCase or lowercase:
  `persistentVolume.yml`, `service.yml`. Use the `.yml` extension for new files.
- **Field order:** `apiVersion`, `kind`, `metadata`, `spec`.
- **2-space indentation**, no tabs, no trailing whitespace.
- **Always set `metadata.namespace`** on namespaced resources (default to `nginx`
  for the examples) so files apply correctly without `-n`.
- **Labels:** use `app: <name>` at minimum; selectors and template labels must match.
- **Image tags:** pin a specific version (e.g. `nginx:1.27`) in new manifests;
  avoid `:latest`.
- **Resources:** set `resources.requests` and `resources.limits` on containers
  in new or edited workloads.
- **Probes:** add `readinessProbe` / `livenessProbe` for long-running workloads
  where it helps the lesson.
- Use stable API versions only (`apps/v1`, `networking.k8s.io/v1`, `v1`).
- Every manifest must pass `kubectl apply --dry-run=client -f <file>`.

## Shell script standards

- Start with `#!/bin/bash` and `set -e` + `set -o pipefail`.
- Make scripts idempotent: check `command -v <tool>` before installing.
- Detect architecture with `uname -m` when downloading binaries.
- Pin tool versions explicitly (e.g. kind `v0.29.0`) and update them in one place.
- Quote variables (`"$USER"`, `"$ARCH"`).
- Use `chmod +x`, not `chmod 777`, in docs and scripts.
- Check with `shellcheck installer.sh` before committing.

## Documentation standards

- Each folder has a guide (`README.md` or `<tool>_installer.md`) with numbered steps.
- Put every command in a fenced code block with a language tag (```` ```bash ````, ```` ```yaml ````).
- When adding a manifest, add a short section to the relevant README that explains
  what it demonstrates and how to apply and verify it.
- Keep the cluster name, ports and versions in docs in sync with
  `kind-config.yml` and `installer.sh`.

## Security

- Never commit kubeconfig files, tokens, `.env` files, or keys (see `.gitignore`).
- `dashboard-admin-user.yml` grants `cluster-admin`; it is for **local learning
  clusters only**. Don't reuse it elsewhere, and say so in the docs.
- Don't put real credentials in `Secret` manifests; use placeholders.

## Git workflow

- Default branch: `main`; remote: `https://github.com/Nure/k8s-deep-dive`.
- Small, focused commits with imperative messages: `Add StatefulSet example`,
  `Fix ingress path for nginx service`.
- Before committing: dry-run manifests, run shellcheck on changed scripts,
  and update the matching README.

## Agent rules

- Don't run commands that create, change or delete clusters (`kind create/delete`,
  `minikube start/delete`, `kubectl apply/delete` against a live context) unless
  the user asks.
- Prefer `--dry-run=client` for validation.
- Don't change the cluster name, node image version, or port mappings without
  updating every file that refers to them.
- Don't commit or push unless the user asks.
