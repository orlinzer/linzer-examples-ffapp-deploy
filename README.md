# linzer-examples-ffapp-deploy

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Helm 3 Umbrella Chart & Kubernetes/GitOps Orchestration for **Linzer Examples Full Featured Application** (**Linzer Hub**).

Orchestrated by [`linzer-examples-ffapp`](https://github.com/orlinzer/linzer-examples-ffapp) — see the [Local Development & Deployment Guide](https://github.com/orlinzer/linzer-examples-ffapp/blob/dev/docs/usage/local-development.md).

---

## Chart Architecture (`ADR-008`)

The umbrella chart [`Chart.yaml`](./Chart.yaml) coordinates **8 modular subcharts** under `charts/`:

| Subchart         | Workload / Role                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| `gw`             | Public NestJS Gateway Deployment, Service, HPA & Ingress (optional ModSecurity WAF annotations) |
| `bl`             | Internal Business Logic Deployment & Service (`ClusterIP`)                                      |
| `worker`         | Background worker / scheduled job workloads                                                     |
| `web`            | Next.js 15 standalone SSR Deployment & Service                                                  |
| `infrastructure` | PostgreSQL / PgBouncer, Redis, MinIO, External Secrets & CronJob backup manifests               |
| `observability`  | Optional Prometheus, Grafana, Tempo, Loki & OTel Collector                                      |
| `ai`             | Optional local AI / Ollama inference service                                                    |
| `rtc`            | Optional LiveKit + TURN real-time media stack                                                   |

### Environment Profiles

- [`values-local-k3s.yaml`](./values-local-k3s.yaml) — Lightweight single-replica profile for local `k3s` / `kind` (ModSecurity, HPA, External Secrets, backups, and optional heavy profiles disabled).
- [`values-prod.yaml`](./values-prod.yaml) — High-availability production profile (`3` `gw`, `3` `bl`, `2` `web`, HPA enabled, ModSecurity WAF on, `externalSecretsEnabled: true`, `backupsEnabled: true`, `observability.enabled: true`).

---

## Validation & Deployment

### Lint & Schema Validate Manifests

From root `linzer-examples-ffapp`:

```sh
./run.sh deploy-lint
```

Or directly inside this repository (requires `helm` and `kubeconform`, or uses Docker fallback images `alpine/helm:3.17.1` and `ghcr.io/yannh/kubeconform:v0.6.7`):

```sh
helm lint --strict .
helm template linzer-hub . -f values-local-k3s.yaml | kubeconform -strict -ignore-missing-schemas -summary
helm template linzer-hub . -f values-prod.yaml | kubeconform -strict -ignore-missing-schemas -summary
```

### Deploy With Helm

```sh
# Local single-node k3s / kind
helm upgrade --install linzer-hub . \
  --namespace linzer-hub --create-namespace \
  -f values-local-k3s.yaml

# Production cluster
helm upgrade --install linzer-hub . \
  --namespace linzer-hub --create-namespace \
  -f values-prod.yaml
```

### GitOps Manifests (`gitops/`)

- **ArgoCD Application:** [`gitops/argocd-application.yaml`](./gitops/argocd-application.yaml)
- **Flux v2 Kustomization:** [`gitops/flux-kustomization.yaml`](./gitops/flux-kustomization.yaml)

---

## License

This repository is licensed under the [MIT License](./LICENSE).
