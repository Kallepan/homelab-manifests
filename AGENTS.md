# Repository tooling

Development tools for this repository are managed in `devbox.json`. Run them from
the Devbox environment rather than relying on tools installed on the host.

Installed tools:

- `helm` — provided by the `kubernetes-helm` package
- `kubectl`
- `kustomize`
- `just`

Start an interactive environment with `devbox shell`, or run a command directly
with `devbox run -- <command>` (for example, `devbox run -- kustomize build
applications/cert-manager/overlays/service`).

# Cluster Management Rules

- **Do NOT apply changes directly to the cluster using `kubectl`** (e.g. `kubectl apply`, `kubectl create`, `kubectl edit`, `kubectl delete`, `kubectl patch`).
- All cluster mutations and state management must go through GitOps (ArgoCD) via repository changes.
- `kubectl` must strictly be used for **read-only inspection and troubleshooting** (e.g. `get`, `describe`, `logs`, `explain`).

# PostgreSQL (CloudNativePG) Conventions

- Whenever adding a CloudNativePG `Cluster` CR (`postgresql.cnpg.io/v1`), also provision a matching `PodMonitor` (`monitoring.coreos.com/v1`) in `base/resources/pod-monitor.yaml` and include it in `base/kustomization.yaml`.
- The `PodMonitor` must include:
  - `metadata.labels.release: kube-prometheus-stack`
  - `spec.namespaceSelector: {}`
  - `spec.podMetricsEndpoints: [{ port: metrics }]`
  - `spec.selector.matchLabels` matching `cnpg.io/cluster: <cluster-name>` and `cnpg.io/podRole: instance`
- Stagger `ScheduledBackup` schedules relative to existing backups so they do not run simultaneously.
