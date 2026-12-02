# Trawler acquisition storage

## Ownership and lifecycle

- Infrastructure owns the retained `marina-fetch` namespace and
  `trawler-acquisitions` PVC through
  [marina-storage](https://github.com/nnvuf-homelab/infrastructure/blob/main/cluster/applications/marina-storage/trawler.yaml).
  Both objects disable Flux pruning. This does not prevent manual deletion.
- Fleet owns the workload mount and rollout settings in
  [the Trawler HelmRelease](https://github.com/nnvuf-homelab/fleet/blob/main/apps/trawler/release.yaml).
- The single replica mounts `/var/lib/trawler`; the journal is
  `acquisitions.sqlite3`. Pod `fsGroup: 65532` permits non-root writes.
  `Recreate` avoids overlapping writers during upgrades, at the cost of brief
  downtime. Do not scale this SQLite service above one replica.
- Storage is `2Gi`, `ReadWriteOnce`, `local-path`, bound to `windows-master`.
  The request is not a hard filesystem quota. There is no automatic journal
  retention or backup schedule yet; monitor host disk space and journal growth.
  Do not assume online expansion is supported by this StorageClass.
- There is no cross-node failover. Moving to another node requires a verified
  backup, a separately provisioned destination, and a controlled restore.

The acquisition API remains private, without an Ingress, service-account token
or backing-store credentials. NetworkPolicy manifests alone do not provide
isolation on this cluster's Flannel configuration.

## Operator-requested stop and journal removal - 2026-12-02

The operator requested permanent removal of the live SQLite journal and its
local snapshot. The journal contained 12 acquisitions and no connector or
connector-call tables. Its PVC remains bound and was not deleted; no verified
backup of the complete journal is known.

Trawler's Deployment is scaled to zero. Its HelmRelease is suspended and has
the in-cluster annotation `kustomize.toolkit.fluxcd.io/reconcile: disabled`,
so Fleet continues reconciling other releases while leaving this hold intact.
Fleet's Git configuration still requests a running Trawler: do not remove the
annotation or resume the HelmRelease without an explicitly approved recovery and
storage initialization plan that satisfies the current production gates.

## PostgreSQL option (not yet deployed)

Trawler can use PostgreSQL via `TRAWLER_DATABASE_URL`. This does not migrate
the existing journal or change the current production deployment. Infrastructure
owns database provisioning and Vault-backed credentials; Fleet owns the
Trawler environment and image reference. Use a dedicated Trawler database and
role, not Lighthouse's application or administrator credentials. The role needs
permission to create and modify Trawler's tables. Verify password authentication
with the dedicated role against the private PostgreSQL service. Database TLS
and certificate verification are not rollout prerequisites for this internal
connection, matching Lighthouse's existing server configuration (`ssl=off`).
Database traffic is not encrypted in transit in this configuration. Do not
expose the database publicly.

The production connector recovery gate still requires separately protected
off-node database and master-key backups and tested recovery. PostgreSQL's
local-path PVC is not a backup, and the existing Lighthouse backup must not be
assumed to cover a separate Trawler database. No backup jobs are enabled by this
change. HTTPS for the private Lighthouse-to-Trawler connection is not a rollout
prerequisite. Private HTTP leaves service tokens, connector credentials and
results unencrypted in transit; keep this service internal. The current
Lighthouse connector client still rejects non-loopback HTTP, so using the
private HTTP Service for managed connectors requires a separate implementation
change. Authentication, owner isolation, recovery and the remaining connector
acceptance gates remain required. Public acquisition URLs and external MCP
endpoints remain HTTPS-only.

### Published implementation and backup tooling

Trawler `9528ff1` publishes the PostgreSQL implementation. Shipyard run
`46924155245` passed quality, source security, container publication and
promotion, opening Fleet PR #90. This is publication evidence, not a production
database switch.
The published image is
`ghcr.io/nnvuf-homelab/trawler@sha256:e1531121c4aeae5209a96dab92451f9c5773c7f3274c1ee86b6f68322c26ae01`.

Infrastructure's `scripts/trawler-backup.py` is a dedicated operator-run
PostgreSQL backup workflow, separate from Lighthouse's backup. It streams only
the `trawler` database from `lighthouse-postgres-0` through the authenticated
Kubernetes exec connection and SSH to `HwHiAiUser@192.168.2.52`. The remote host
encrypts directly into a private partial file in `~/trawler-backups`, using the
operator-approved age recipient. It does not retrieve the connector master key
or any database password. It requires the already provisioned `trawler` role and
three application tables; it does not provision them.

Before publishing an archive and its checksum receipt, the workflow decrypts
with `~/trawler-keys/identity.txt`, checks the plaintext stream hash and restores
into an isolated, network-disabled PostgreSQL 17 container with temporary
in-memory data. Each receipt records restored acquisition, connector and call
row counts. This verifies logical database restoration, not connector-key
decryption or the safety of replaying external calls.

After a successful restore, it removes only matching archives older than seven
days whose receipts and ciphertext hashes verify. The newly verified archive
is retained; missing or invalid old receipts fail closed. Concurrent runs are
rejected by a host-local lock. Keep the Orange Pi online and Docker available.
Transfers exceeding 256 MiB or ten minutes fail explicitly; review capacity
before the database approaches these limits.

Run from the Windows workspace after production database initialization and
the database-authentication and recovery gates are satisfied:

```powershell
python Infrastructure\scripts\trawler-backup.py `
  --context homelab `
  --ssh-key "$HOME\.ssh\trawler-backup" `
  --acknowledge-production
```

The exact backup runner passed an isolated Orange Pi integration drill with
synthetic acquisition, encrypted-byte and durable-call rows. The drill also
verified seven-day pruning, preservation of current archives and unrelated
files, and refusal to prune an unverified archive. Disposable databases and
test archives were removed. This is not a production backup or credential
decryption acceptance.

The operator removed database TLS as a rollout prerequisite on 2026-12-02;
the server's `ssl=off` setting is not a blocker. Production backup/restore
verification and controlled startup remain required.

### Dedicated database provisioned - 2026-12-02

The operator explicitly authorized creation of the `trawler` database and role
on the existing PostgreSQL server. The database is owned by `trawler`; the role
uses the existing Vault-backed `trawler-postgres` password. It has no
superuser, database-creation, role-creation, replication or row-security-bypass
privileges and no role memberships. PUBLIC database privileges were revoked.
Lighthouse's `marina` database and role were not modified.

Verified password-authenticated TCP login, rejection of an incorrect password,
database ownership and transactional create/insert/read permissions. The write
probe was rolled back: no application tables have been initialized. The former
SQLite journal was explicitly deleted, so there is no journal to migrate.
Trawler remains at zero replicas; no backup schedule or application rollout
was activated. Lighthouse API and worker both remained Ready at 1/1.

The initial helper pods scheduled on `orangepi-worker` could not resolve the
PostgreSQL Service or reach its pod IP. Provisioning instead ran through
authenticated Kubernetes exec in the existing PostgreSQL pod, using its own
non-loopback IP for password-authentication verification. This does not prove
application-to-database connectivity from other pods. All three temporary helper
Jobs and their pods were removed.

### Cross-node database connectivity - 2026-12-03

After an operator-requested K3s control-plane restart, node-pinned PostgreSQL
client Jobs on `windows-master` and `orangepi-worker` each completed four
checks over 90 seconds: Service DNS, the dedicated role's authenticated login,
temporary-table writes and reads, and rejection of an incorrect password.
A separate Orange Pi Job in `marina-fetch` verified Service DNS and TCP
readiness over the same period; it did not authenticate using the application
Secret. The published Trawler image also passed four authenticated checks on
`windows-master`, but its digest has no ARM64 image, so it could not be used
on the Orange Pi. Temporary test Jobs were removed.

Both nodes reported the VXLAN backend after the restart. The WSL startup task
was running the port-registration watcher documented in Infrastructure's
WSL2 architecture ADR. The check did not establish the cause of the earlier
concurrent backend changes or verify behavior after a Windows reboot.
Lighthouse's worker had intermittent model readiness failures before the
restart and recovered to Ready afterward. Trawler remains stopped; production
backup and release gates are unchanged.

### Controlled migration

Do not set the production database URL until the new image and dependencies
are ready and a migration is explicitly authorized. Before switching, satisfy
the recovery gate; stop new requests and learning workers, drain in-flight
acquisitions and connector calls, stop the SQLite writer, and reconcile any
uncertain external calls. Keep the SQLite PVC and encryption key intact.

With writers stopped, create and verify a protected SQLite backup. Supply the
dedicated PostgreSQL URL through a protected environment, then run the new
image's migration utility against that journal:

```bash
trawler-migrate-postgres --source /var/lib/trawler/acquisitions.sqlite3 --acknowledge-quiesced
```

The utility checks SQLite integrity, copies acquisitions, encrypted credentials
and call IDs in one PostgreSQL transaction, verifies row counts, and refuses a
nonempty target. Missing both connector tables is allowed for older journals;
an incomplete connector schema is rejected. It does not copy or print the
encryption key. Keep the destination isolated from application writers during
migration. Verify stored acquisitions, credential decryption, owner isolation
and retained call outcomes before updating Fleet's protected database URL and
starting Trawler. Then verify readiness and controlled end-to-end behavior.

Keeping the SQLite PVC alone is not a safe rollback after PostgreSQL accepts new
writes: switching back would lose those writes and call IDs. Stop writers and
reconcile external calls first; reverse migration is not implemented. Do not
delete the retained PVC. Review database capacity and the impact on Lighthouse
before sharing its PostgreSQL server.

## Accepted migration - 2026-11-03

Infrastructure `c2faf8a` provisioned the PVC. Fleet `1ed6e58` added the mount;
`cad6dce` explicitly cleared the obsolete rolling-update configuration.
The transition initially failed Kubernetes admission because server-side apply
retained `strategy.rollingUpdate` while setting `type: Recreate`. With Helm
reconciliation suspended, a one-time merge patch removed `rollingUpdate`;
resuming and resetting reconciliation then succeeded. No PVC replacement was
needed.

Before switching storage, traffic was paused, in-flight work drained, and a
SQLite online backup was taken. The original pod was stopped before a temporary
non-root restore pod populated the PVC. The helper was subsequently deleted.

Verified evidence:

- The restored backup matched SHA-256
  `6a32f0ea6eda2518b1d21a4e0e4542061b98dde9f48d8f459f1ff01d3ea0897f`.
- Both original records survived, including the recorded failed acquisition.
- A new `https://example.com/` acquisition returned 201; a loopback target
  returned 422 and retained an explicit error.
- All four complete database rows survived replacement of the mounted pod
  unchanged. `PRAGMA quick_check` returned `ok`; the PVC UID stayed
  `72ee007f-762c-455f-97f4-f9006711587e`.
- HelmRelease reconciliation is Ready and unsuspended at
  `0.1.0+cad6dcef018c`. The normal Service selector was restored; readiness
  through the ClusterIP Service returned 200.
- The promoted image remains
  `ghcr.io/nnvuf-homelab/trawler@sha256:98f6fa6fa46f002f772282975535f9d1980607369254bfe55e6ea9edd091ea7b`.

The workstation's local session recovery artifacts are
`trawler-pre-pvc.sqlite3`, `trawler-pvc-migration.json` and
`trawler-pvc-acceptance.json`. Keep the backup private and retain it until a
newer verified backup supersedes it. A local copy is not off-host recovery.
These artifacts are not stored in Git.

Routine readiness, retry and alert responses are summarized in
[MARINA operations](marina-operations.md#trawler). The Lighthouse backup timer
does not include Trawler's journal; retain its separate SQLite backup until
independent journal custody is verified.

## Backup, restore and rollback

1. Use SQLite's online backup API for a consistent snapshot; do not copy a live
   database file directly. Validate the snapshot with `PRAGMA quick_check`,
   record its hash and row count, and retain it outside the pod.
2. Before restoring, suspend the HelmRelease, pause new Service traffic, allow
   in-flight acquisitions to drain, and stop the sole writer. Keep the existing
   PVC intact. Back up the current journal before replacing any data.
3. Use a temporary, non-root, no-service-account-token helper mounting the same
   claim. Restore the verified snapshot and validate integrity and records
   before restarting the workload. Remove the helper, resume reconciliation,
   verify readiness and restore the normal Service selector.
4. Roll back application images only while preserving the PVC, mount and
   single-writer configuration. Reverting to the old ephemeral template would
   hide the retained history and lose new container-local records on restart.
   Never delete the bound claim or namespace to repair a rollout.

## Subsequent controlled-ingestion acceptance - 2026-11-03

Fleet PR #22 merged as `7451129`, deploying the validated-address fallback fix
from Trawler `2bea1f7`. The image is now
`ghcr.io/nnvuf-homelab/trawler@sha256:13f6b3e77a682b241eb1f0067a9d2c3a63f1eb9d8bd46dae9dcab8fa54871e1f`.
Helm reconciliation passed with the same PVC UID, mount, group and Recreate
strategy. Historical records and SQLite integrity remained intact.

The official Foundry guide fetched successfully through the promoted API.
The operator uploaded retained acquisition
`e53a08ff-1f84-4606-a5c3-672bc8c8058f` using their private session; Lighthouse
document `34e762e2-6c9e-4d47-aeb0-18bc10c1ebe3` became Ready/version 1.
Repeated handoff returned the same document, not a duplicate.

A deliberately invalid session caused a non-followed HTTP 302. The journal
recorded the failed handoff without losing fetched content; a valid-session
retry cleared the error and returned the same indexed document. MARINA search
and source retrieval verified its SDK installation and login passage.
Chartroom source inspection passed. Answer completeness and numbered-step
presentation remain separate Lighthouse follow-up work, not storage failures.
