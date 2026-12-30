---
name: cnpg-major-upgrade
description: >-
  Use this skill when planning or executing a PostgreSQL major version upgrade
  on CloudNativePG (CNPG) clusters in this repository, including pre-flight
  compatibility checks, GitOps manifest updates with S3 backup archive
  isolation, rollout verification, and ad-hoc post-upgrade backups.
---

# CloudNativePG Major Version Upgrade

Runbook for performing declarative offline in-place PostgreSQL major version
upgrades (`pg_upgrade --link`) on CNPG clusters in `homelab-manifests`.

Use Devbox-managed tools and the `service` cluster kubeconfig:

```sh
devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig ...
```

## 1. Pre-Flight Checks

1. **Operator & cluster prerequisites** (read-only):
   - Confirm the CNPG operator is `>= 1.26.0` (supports declarative offline
     in-place major upgrades):
     ```sh
     devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig get deploy -n cnpg-system -o wide
     ```
   - Confirm `.status.pgDataImageInfo` is populated, the cluster is in
     `Cluster in healthy state`, and a recent backup completed:
     ```sh
     devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig get clusters.postgresql.cnpg.io -A -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,SPEC_IMAGE:.spec.imageName,CURRENT_IMAGE:.status.image,PG_DATA_VER:.status.pgDataImageInfo.majorVersion,PHASE:.status.phase,LAST_BACKUP:.status.lastSuccessfulBackup'
     ```
2. **Same OS distribution**:
   - Source and target images **must** share the same Debian distribution family
     (e.g., `18.7-system-trixie` -> `19.0-system-trixie`). Cross-OS in-place
     upgrades (e.g., `bookworm` -> `trixie`) are not supported.
3. **Application compatibility**:
   - Verify the application version supports the target PostgreSQL major version
     before upgrading.
   - Hold or clone-test high-risk or strict apps (for example, SonarQube
     enforces a hard startup DB version check with no bypass flag; GitLab
     supports a bounded PG version range and uses `btree_gist`; Keycloak
     underpins SSO).
   - Check whether the cluster uses `managed.roles` so role reconciliation can
     be verified afterward.
4. **PostgreSQL major-version blockers** (run read-only SQL against the DB):
   - Check installed extensions (`SELECT extname, extversion FROM pg_extension;`)
     are present and compatible in the target image.
   - Check release-specific `pg_upgrade` blockers (for PG 19: deprecated
     `gist_inet_ops` / `gist_cidr_ops` indexes, `MULE_INTERNAL` encoding, CR/LF
     in object names, and MD5 password roles).
5. **Backup method note**:
   - There is no `VolumeSnapshotClass` on the cluster, so `barmanObjectStore` S3
     backups are the sole recovery mechanism.
   - In-tree `spec.backup.barmanObjectStore` is deprecated in CNPG 1.31 and
     removed in CNPG 1.32 in favor of the Barman Cloud CNPG-I plugin. Do not
     upgrade `cnpg-operator` past `1.31.x` until migrated.

## 2. Rollout Strategy

- **One PR per cluster**, branched off `main`. ArgoCD has automated sync with
  `selfHeal: true`, so merging immediately triggers the offline upgrade
  (`pg_upgrade --link` shuts down primary and standby pods, upgrades `PGDATA`,
  and re-clones the standby replica).
- **Canary low-risk clusters first** (e.g., `argo-workflows`, `backstage`,
  `mattermost`) before higher-risk clusters.
- **Watch for multi-cluster manifests**: files like
  `applications/gitlab/base/resources/cluster.yaml` contain multiple `Cluster`
  CRs (`gitlab-postgresql` and `gitlab-registry-postgresql`). Always inspect
  `git diff` carefully so only the intended cluster is modified.

## 3. GitOps Manifest Changes

In `applications/<app>/base/resources/cluster.yaml`:

1. Bump `spec.imageName` to the target major version on the same OS family:
   ```yaml
   imageName: ghcr.io/cloudnative-pg/postgresql:<major>.<minor>-system-trixie
   ```
2. Set `spec.backup.barmanObjectStore.serverName` directly under
   `destinationPath` in the **same commit**:
   ```yaml
   backup:
     barmanObjectStore:
       destinationPath: s3://pg-backups/<cluster-name>
       serverName: <cluster-name>-pg<major>
   ```
   `pg_upgrade` generates a new System ID and resets the timeline to `1`.
   Changing `serverName` prevents new timeline-1 WALs from colliding with
   pre-upgrade archives and preserves pre-upgrade PITR backups for rollback.
3. Confirm [renovate.json](../../../renovate.json) still tracks the image
   (`customManagers` regex matches `imageName` in
   `applications/.+/base/resources/cluster.ya?ml`).
4. Do not modify `scheduled-backup.yaml`.
5. Validate locally:
   ```sh
   devbox run -- kustomize build applications/<app>/overlays/service > /dev/null
   git diff
   ```
6. Commit on a dedicated branch (`feat/<app>-postgresql-<major>`), push, and
   open a PR against `main` noting offline downtime, `serverName` isolation, and
   the immediate post-merge backup requirement.

## 4. Post-Merge Verification (Read-Only)

Monitor the upgrade and verify health:

```sh
devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig -n <ns> get clusters.postgresql.cnpg.io,jobs,pods -w
```

Confirm all of the following:

- `.status.phase` is `Cluster in healthy state` with `2/2` instances ready.
- `.status.pgDataImageInfo` reports the new image and `majorVersion`:
  ```sh
  devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig -n <ns> get cluster <cluster-name> -o jsonpath='{.status.pgDataImageInfo}{"\n"}{.status.phase}{"\n"}'
  ```
- Conditions show `ContinuousArchiving=True`, `ReplicasHealthy=True`, and
  `Ready=True`:
  ```sh
  devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig -n <ns> get cluster <cluster-name> -o jsonpath='{range .status.conditions[*]}{.type}{"="}{.status}{" ("}{.reason}{": "}{.message}{")\n"}{end}'
  ```
- Application pods reconnect cleanly without database/driver errors.

### Rollback Rules

- **If the `*-major-upgrade` Job fails**: revert `imageName` (and `serverName`)
  in Git. CNPG cleans up the failed job and boots the original major version
  untouched.
- **Once `pg_upgrade` succeeds**: in-place downgrade is blocked by CNPG's
  webhook. Rolling back requires bootstrapping a new cluster via
  `spec.bootstrap.recovery` from the preserved pre-upgrade S3 archive (the old
  `serverName`).

## 5. Post-Upgrade Ad-Hoc Base Backup (CLI, Not GitOps)

PITR cannot cross major version boundaries. Trigger a fresh base backup
immediately after the upgrade completes rather than waiting for the nightly
`ScheduledBackup`.

**Do not commit one-off `Backup` CRs to Git.** Because `AGENTS.md` restricts
`kubectl` to read-only operations by default, obtain explicit user
confirmation before running `kubectl create`.

```sh
devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig create -f - <<'EOF'
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: <cluster-name>-post-pg<major>-upgrade
  namespace: <ns>
spec:
  method: barmanObjectStore
  cluster:
    name: <cluster-name>
EOF
```

Verify completion and updated recoverability baseline:

```sh
devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig -n <ns> get backup <cluster-name>-post-pg<major>-upgrade -o wide
devbox run -- kubectl --kubeconfig ~/homelab/cluster-bootstrap/output/service/configs/kubeconfig -n <ns> get cluster <cluster-name> -o jsonpath='{.status.lastSuccessfulBackup}{"\n"}{.status.firstRecoverabilityPoint}{"\n"}'
```

## 6. Post-Soak Cleanup

`retentionPolicy` only prunes backups under the new `serverName`. After a 2–4
week soak period (once the old rollback point is no longer needed), manually
delete the old prefix from S3:

`s3://pg-backups/<cluster-name>/<old-server-name>/`
