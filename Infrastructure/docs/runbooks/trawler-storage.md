# Trawler acquisition storage

## Ownership and lifecycle

- Infrastructure owns the retained `marina-fetch` namespace and
  `trawler-acquisitions` PVC through
  [marina-storage](https://github.com/nnvuf-homelab/infrastructure/blob/main/cluster/applications/marina-storage/trawler.yaml).
  Both objects disable Flux pruning. This does not prevent manual deletion.
- Fleet owns the workload mount and rollout settings in
  [the Trawler HelmRelease](https://github.com/nnvuf-homelab/fleet/blob/main/apps/trawler/release.yaml).
- The single replica uses the dedicated `trawler` PostgreSQL database through
  the Vault-backed `trawler-credentials` Secret. It retains the
  `/var/lib/trawler` PVC mount and `fsGroup: 65532`; `Recreate` causes brief
  downtime during upgrades. Keep one replica.
- Storage is `2Gi`, `ReadWriteOnce`, `local-path`, bound to `windows-master`.
  The PVC is retained, but PostgreSQL stores the current journal on the
  PostgreSQL server's separate local-path volume. Monitor disk and database
  growth; do not assume online expansion is supported by this StorageClass.
- There is no cross-node failover. Moving to another node requires a verified
  backup, a separately provisioned destination, and a controlled restore.

The acquisition API remains private, without an Ingress or service-account
token. Flannel itself does not enforce NetworkPolicy; actual enforcement by
the K3s policy controller must be verified, not assumed.

## Private ingress verification - 2026-12-04

Infrastructure `2d34fcc` selects `fetch-worker` and permits TCP 8080 from
Lighthouse pods in `marina-core` and Prometheus pods in `monitoring`. A
temporary, isolated pod test first verified both allowed and denied connections
with the live K3s policy controller. After reconciliation, the actual Lighthouse
and Prometheus pods reached `/ready`; a `marina-mcp` pod that could reach the
Service before the policy could not reach it afterward. The Trawler pod stayed
Ready. This restricts pod traffic but does not protect against privileged nodes
or principals that can create pods with trusted labels.

The internal HTTP-capable Trawler and Lighthouse images were promoted by Fleet
PRs #91 and #92. Infrastructure `e654d2a` synchronizes the connector key and
matching service token from Vault. Fleet `758fc85` configured Trawler's private
connector API; `db047d3` enabled managed mode on Lighthouse roles.
Authenticated internal requests succeeded; missing and invalid tokens were
rejected. A temporary synthetic connector verified owner isolation and
discovered three Microsoft Learn tools before removal. User-session approval
and execution remain unverified.

The operator reported that the independently recovered key matched the Vault
key and decrypted a restored synthetic connector in a local test. A scheduled
production PostgreSQL backup after enablement restored two acquisitions and
zero connectors/calls on the Orange Pi; this is not a restore test of a
production connector credential.

## PostgreSQL rollout - 2026-12-03

Fleet `3889631` supplies the database Secret and the promoted image below.
The HelmRelease was resumed after initialization and backup verification.
The Ready `fetch-worker` pod ran on the NVIDIA `windows-master` node, with the
retained PVC mounted. The dedicated role authenticated to PostgreSQL; the
empty schema was initialized without migrating the deleted SQLite journal.

A public `https://example.com/` acquisition returned 201 and a loopback target
returned 422. Both persisted across a controlled deployment restart and were
verified in PostgreSQL. The scheduled backup subsequently restored two
acquisitions, zero connectors and zero connector calls on the Orange Pi.
Managed MCP connectors were still disabled at this point; later enablement
and recovery evidence are recorded above.

The Windows Scheduled Task `Homelab-Trawler-Backup` runs daily at 02:00 local
time as the configured user using S4U, with StartWhenAvailable and no overlapping
runs. A run under that identity completed with exit code 0; check Task
Scheduler's last result and the off-host receipt after each run. There is no
separate failure alert. The task depends on Windows, the user account,
`D:\Workspace\homelab\Infrastructure\scripts\trawler-backup.py`, kubeconfig,
the dedicated SSH key, and the Orange Pi being available.

## Historical: operator-requested stop and journal removal - 2026-12-02

The operator requested permanent removal of the live SQLite journal and its
local snapshot. The journal contained 12 acquisitions and no connector or
connector-call tables. Its PVC remains bound and was not deleted; no verified
backup of the complete journal is known.

At that time the Deployment was scaled to zero and the HelmRelease held.
The hold was subsequently released as described above.

## PostgreSQL configuration

Trawler uses PostgreSQL via `TRAWLER_DATABASE_URL`. Infrastructure owns
database provisioning and Vault-backed credentials; Fleet owns the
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
assumed to cover a separate Trawler database. The database backup does not
include the connector master key. HTTPS for the private Lighthouse-to-Trawler
connection is not a rollout prerequisite. Private HTTP leaves service tokens,
connector credentials and results unencrypted in transit; keep this service
internal. Updated application images support explicitly opted-in internal
HTTP but must be promoted before this is available in production; see the
[connector setup](../../../trawler/README.md#managed-mcp-connectors).
Authentication, owner isolation, recovery and the remaining connector
acceptance gates remain required. Public acquisition URLs and external MCP
endpoints remain HTTPS-only.

### Published implementation and backup tooling

Trawler `9528ff1` publishes the PostgreSQL implementation. Shipyard run
`46924155245` passed quality, source security, container publication and
promotion, opening Fleet PR #90, which was merged.
The published image is
`ghcr.io/nnvuf-homelab/trawler@sha256:e1531121c4aeae5209a96dab92451f9c5773c7f3274c1ee86b6f68322c26ae01`.

Infrastructure's `scripts/trawler-backup.py` is a dedicated scheduled or
operator-run PostgreSQL backup workflow, separate from Lighthouse's backup. It streams only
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

The backup runner also passed an isolated Orange Pi integration drill with
synthetic acquisition, encrypted-byte and durable-call rows. The drill also
verified seven-day pruning, preservation of current archives and unrelated
files, and refusal to prune an unverified archive. Disposable databases and
test archives were removed. This drill did not verify connector credential
decryption.

The operator removed database TLS as a rollout prerequisite on 2026-12-02;
the server's `ssl=off` setting is not a blocker.

### Historical: dedicated database provisioned - 2026-12-02

The operator explicitly authorized creation of the `trawler` database and role
on the existing PostgreSQL server. The database is owned by `trawler`; the role
uses the existing Vault-backed `trawler-postgres` password. It has no
superuser, database-creation, role-creation, replication or row-security-bypass
privileges and no role memberships. PUBLIC database privileges were revoked.
Lighthouse's `marina` database and role were not modified.

Verified password-authenticated TCP login, rejection of an incorrect password,
database ownership and transactional create/insert/read permissions. The write
probe was rolled back; application tables were initialized later. The former
SQLite journal was explicitly deleted, so there is no journal to migrate.
At that point Trawler remained at zero replicas with no backup schedule.
Lighthouse API and worker both remained Ready at 1/1.

The initial helper pods scheduled on `orangepi-worker` could not resolve the
PostgreSQL Service or reach its pod IP. Provisioning instead ran through
authenticated Kubernetes exec in the existing PostgreSQL pod, using its own
non-loopback IP for password-authentication verification. This does not prove
application-to-database connectivity from other pods. All three temporary helper
Jobs and their pods were removed.

### Historical: cross-node database connectivity - 2026-12-03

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
restart and recovered to Ready afterward. Trawler was still stopped at the
time of these checks; the subsequent rollout is recorded above.

### Controlled migration from a separate SQLite journal

This procedure applies to a future separately authorized migration, not the
current deployment; the former production journal has been deleted.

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

## Historical: accepted SQLite migration - 2026-11-03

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
`trawler-pvc-acceptance.json` were not stored in Git. The SQLite journal and
local snapshot were subsequently removed at the operator's request.

Routine readiness, retry and alert responses are summarized in
[MARINA operations](marina-operations.md#trawler).

## Historical: SQLite backup, restore and rollback

These steps describe the former SQLite deployment, not the current PostgreSQL
database. Do not switch back to SQLite after PostgreSQL accepts writes; reverse
migration is not implemented. Preserve the PostgreSQL data and retained PVC.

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

## Historical: subsequent controlled-ingestion acceptance - 2026-11-03

Fleet PR #22 merged as `7451129`, deploying the validated-address fallback fix
from Trawler `2bea1f7`. The image at that time was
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
