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

## Kubeconfig

The kubeconfig for the `service` cluster is located at `~/homelab/cluster-bootstrap/output/service/configs/kubeconfig`.

Use it with the Devbox-managed `kubectl` (and `helm`) tools either by passing `--kubeconfig` or setting `KUBECONFIG`:

```sh
devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig get pods -A
# or
KUBECONFIG=~/homelab/cluster-bootstrap/output/service/configs/kubeconfig devbox run -- kubectl get pods -A
```

The same flag or environment variable works with `helm` and inside `devbox shell`.

# PostgreSQL (CloudNativePG) Conventions

- Whenever adding a CloudNativePG `Cluster` CR (`postgresql.cnpg.io/v1`), also provision a matching `PodMonitor` (`monitoring.coreos.com/v1`) in `base/resources/pod-monitor.yaml` and include it in `base/kustomization.yaml`.
- The `PodMonitor` must include:
  - `metadata.labels.release: kube-prometheus-stack`
  - `spec.namespaceSelector: {}`
  - `spec.podMetricsEndpoints: [{ port: metrics }]`
  - `spec.selector.matchLabels` matching `cnpg.io/cluster: <cluster-name>` and `cnpg.io/podRole: instance`
- Stagger `ScheduledBackup` schedules relative to existing backups so they do not run simultaneously.
- Explicitly pin `spec.imageName` (tracked by Renovate via `customManagers` in `renovate.json`), set `spec.resources` (`requests` and `limits`), and configure `spec.affinity` (`enablePodAntiAffinity: true`, `topologyKey: kubernetes.io/hostname`, `podAntiAffinityType: required`) on every `Cluster` CR.

# Renovate / Dependency Tracking

Whenever adding or updating container images, Helm charts, operator-managed versions, or remote URLs/binaries, check `renovate.json` to ensure Renovate tracks them:

- Pin ArgoCD Helm chart `targetRevision` values explicitly so the `argocd` manager tracks them.
- Standard Kubernetes workloads (`Deployment`, `DaemonSet`, `StatefulSet`, `Job`, `CronJob`) under `applications/**/*.yaml` are picked up by the `kubernetes` manager, whereas images embedded in ArgoCD `Application` `valuesObject` blocks or custom CRDs (e.g., `Cluster.spec.imageName`, `RenovateJob.spec.image`, `Kafka.spec.kafka.version`, `GitLab.spec.chart.version`, `Mattermost.spec.version`) require a `customManagers` regex in `renovate.json`.
- Images using non-semver tags (such as date-SHA tags like `YYYY.MM.DD-<sha>`) require a `packageRules` `versioning` override in `renovate.json`.
- Remote URLs in `kustomization.yaml` (raw GitHub files or release downloads) must carry a `# renovate: datasource=... depName=... versioning=...` comment matching the `customManagers` regexes in `renovate.json`.
- When deleting or refactoring manifests or workflows, remove any `customManagers` regexes in `renovate.json` that no longer match files in the repository.
