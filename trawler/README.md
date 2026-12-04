# Trawler

MARINA's operator-controlled HTTPS acquisition service. It fetches
and normalizes public text, retains provenance and durable outcomes, and hands
documents to Lighthouse through the existing upload API.

## Managed MCP connectors

The connector implementation is disabled unless both
`TRAWLER_CONNECTOR_ENCRYPTION_KEY` and `TRAWLER_CONNECTOR_SERVICE_TOKEN` are
configured. Lighthouse additionally requires `MARINA_CONVERSATIONS_ENABLED`,
`MARINA_LEARNING_ENABLED`, `MARINA_CONNECTORS_ENABLED`,
`MARINA_TRAWLER_CONNECTORS_ENABLED`, `MARINA_TRAWLER_CONNECTOR_URL`, and
`MARINA_TRAWLER_CONNECTOR_TOKEN`. The two service tokens must match and contain
at least 32 printable ASCII characters. Generate the encryption key as 32 random
bytes encoded with standard Base64; keep it separate from the token and journal.
For private Kubernetes Service HTTP, compatible Lighthouse and Trawler images
must be promoted before configuring
`MARINA_TRAWLER_CONNECTOR_ALLOW_INTERNAL_HTTP=true` and
`TRAWLER_CONNECTOR_ALLOW_INTERNAL_HTTP=true`, respectively. Both settings default
to false. Lighthouse allows non-loopback HTTP only for a fully qualified
`<service>.<namespace>.svc.cluster.local` hostname, such as
`http://fetch-worker.marina-fetch.svc.cluster.local:8080`. HTTPS with certificate
validation and loopback HTTP continue to work without these settings.

The Trawler setting permits authenticated connector requests over HTTP from
any reachable client; it does not verify the caller is internal. Service DNS is
not proof of network isolation. Keep Trawler private and restrict access by
enforceable network controls. The K3s NetworkPolicy controller was verified
separately from Flannel on 2026-12-04; the Trawler policy allows Lighthouse and
Prometheus pods only. Policies do not protect against privileged nodes or
principals able to impersonate allowed pod labels. HTTP leaves service tokens,
connector credentials and results unencrypted in transit. Do not expose Trawler
publicly. These settings alone do not enable managed connectors.

Store both secrets in approved local-only or Vault-backed workflows, never in
Git. User API keys are encrypted with AES-GCM in the Trawler state store;
the encryption key is not stored there. The journal also contains connector
metadata and retained MCP results, which may contain sensitive data and are not
encrypted by this feature. Protect filesystem access, backups and transport.
Authentication header names and prefixes are also stored in plaintext; put
the secret itself only in the API-key field.
Connector endpoints are public HTTPS without URL query credentials; API keys
are sent in the user-selected header and prefix. Redirects and private DNS
destinations are rejected. Only MCP Streamable HTTP is supported.

Back up the journal and its encryption key separately using protected off-node
storage and test recovery before enabling this feature. Losing the key makes
stored credentials unrecoverable. Master-key rotation/re-encryption is not
implemented: replacing the key alone breaks existing credentials. Individual
users can replace their API keys, which disables the connector and clears tool
permissions until rediscovery. Retained call IDs are required to prevent replay;
restoring an older journal may lose those IDs, so suspend workers and reconcile
possibly completed external calls before any restart. The 2026-12-04 key check decrypted a synthetic connector in a restored local
SQLite snapshot using the separately recovered key; the independent PostgreSQL
backup restore verified acquisition rows. A production connector credential
has not yet been restored and decrypted on the backup host.

Managed mode was enabled in production on 2026-12-04. Live service-level tests
verified authentication, synthetic-owner isolation and discovery of Microsoft
Learn tools; authenticated user-session approval and execution remain to be
accepted. PostgreSQL requires
an isolated database role and password authentication over the private service.
Database TLS is not a rollout prerequisite for the current internal deployment;
database traffic is unencrypted, matching Lighthouse's existing server setup.
HTTPS is also not a rollout prerequisite for the private Lighthouse-to-Trawler
connection. Public acquisition URLs and external MCP endpoints remain HTTPS-only.
Configure the application image and Fleet release separately from Infrastructure-owned
service access and secret dependencies. Roll back only after draining or stopping the
learning workers and disabling managed mode on both API and workers; preserve
the journal and key, and reconcile in-flight calls. Legacy Microsoft Learn
settings are separate and are not automatically migrated. Do not resume releases
or mutate the cluster as part of this documentation.

```bash
python -m venv .venv
python -m pip install -e ".[dev]"
pytest
export TRAWLER_STATE_PATH="$PWD/.local/acquisitions.sqlite3"
trawler-service
```

Local service binding defaults to `127.0.0.1:8080`. `docker compose up --build`
exposes `127.0.0.1:8090` and retains the acquisition journal in a named volume.
The container uses a non-root UID. It needs no model, database, object-store,
Kubernetes or Lighthouse credentials.

For PostgreSQL, supply a private `TRAWLER_DATABASE_URL` using the
`postgresql://` or `postgres://` scheme. The application creates its own
tables in the configured database's default schema; use a dedicated database
and least-privilege role with permission to create those tables. PostgreSQL
takes precedence over `TRAWLER_STATE_PATH`, without falling back to SQLite if
it is unavailable. The Compose service forwards `TRAWLER_DATABASE_URL` from
the local environment; Compose does not create PostgreSQL. Supply a hostname
reachable from the container and do not share expanded Compose configuration,
which can contain the database password.

Switching a running installation is a data migration, not merely an environment
change. Follow the [storage runbook](../Infrastructure/docs/runbooks/trawler-storage.md);
the PostgreSQL option does not copy an existing SQLite journal automatically.
Keep the connector encryption key in Vault separately from the database.

### Docker-only local setup (PowerShell)

```powershell
Set-Location D:\Workspace\homelab\trawler
docker compose up --build -d --wait fetch-worker
Invoke-RestMethod http://127.0.0.1:8090/ready
Start-Process http://127.0.0.1:8090/docs
```

The Swagger UI supports acquisition, outcome inspection and retries without
installing Python locally. For example:

```powershell
Invoke-RestMethod http://127.0.0.1:8090/v1/acquisitions `
  -Method Post -ContentType application/json `
  -Body '{"url":"https://example.com/"}'
```

To upload to an existing Lighthouse deployment, set the two operator environment
variables described below, then use the optional helper container:

```powershell
docker compose --profile tools run --rm ingest https://example.com/ `
  --trawler http://127.0.0.1:8080 `
  --collection <existing-collection-uuid> `
  --lighthouse https://marina.nnvuf.uk
```

The helper shares the fetch container's network namespace, so its local Trawler
port is **8080**, not host port 8090. Only this one-shot helper receives the
Lighthouse session cookie. The URL-fetch service receives no Lighthouse credentials.
Do not share `docker compose config` output when operator credentials are set:
Compose expands the helper's environment values.

Use `docker compose logs fetch-worker` for diagnostics and
`docker compose down` to stop. Do not add `-v` unless you intend to delete the
retained acquisition history. This stack runs Trawler only; it does not start
Lighthouse, Authentik, Ollama or Qdrant.

## Fetch and ingest

Set `LIGHTHOUSE_SESSION_COOKIE` and `LIGHTHOUSE_ORIGIN` in the operator's local
environment (never in Trawler's service/container). Use a current user's browser
session and the existing Chartroom origin; the read-only MCP OAuth token cannot
authorize document uploads.

```bash
trawler-ingest https://example.com/ \
  --collection <existing-collection-uuid> \
  --lighthouse https://marina.nnvuf.uk
```

For Compose, add `--trawler http://127.0.0.1:8090`. Credentials are sent only to
the configured Lighthouse origin, with its CSRF Origin header. Service origins
must use HTTPS, except local loopback HTTP; redirects and proxy environment
inheritance are disabled. Lighthouse still enforces collection ownership.

The command uploads a `.txt` document through
`POST /v1/collections/{id}/documents`, not a second ingestion route. The document
contains requested/final URLs, redirect chain, UTC acquisition time, MIME type,
original-response SHA-256 and normalized text. Lighthouse's existing worker
creates line-based citations. The returned document ID is initially queued;
track its processing status through Lighthouse's existing document endpoint.
HTML extraction prefers nonempty article content, then main content, then the
remaining document. Navigation, headers/footers, sidebars, forms/buttons,
explicitly hidden elements and scripts/styles are excluded. Headings become
Markdown headings, list items retain boundaries, and preformatted code becomes
fenced code with indentation and blank lines intact. No JavaScript or browser
rendering runs; CSS-only visibility and client-rendered content cannot be inferred.
The extractor does not rewrite an article into a preferred language or invent
missing provisioning steps.

Markdown fences and blank lines are retained during normalization. Code lines
over Lighthouse's 4,000-character ingestion limit, excessive HTML nesting and
unclosed HTML code blocks fail explicitly rather than silently corrupting code.
The original response SHA-256 remains provenance for the fetched bytes, not a
hash of the normalized Markdown. Existing stored acquisitions are not rewritten;
acquire a new result to use the updated extractor.

If upload fails, its outcome is recorded and the acquisition ID is reported.
After correcting authentication/connectivity, reuse exactly the retained
document without issuing another public fetch:

```bash
trawler-ingest --acquisition <acquisition-uuid> \
  --collection <existing-collection-uuid> \
  --lighthouse https://marina.nnvuf.uk
```

Retrying the same retained content in the same collection uses Lighthouse's
existing hash deduplication. Reacquiring a URL creates a new timestamped source.

## Private operational API

| Route | Purpose |
| --- | --- |
| `POST /v1/targets/validate` | HTTPS URL + DNS snapshot validation; no fetch |
| `POST /v1/acquisitions` | Fetch one URL: `{"url":"https://example.com/"}` |
| `GET /v1/acquisitions?limit=20` | Recent acquisition and handoff outcomes, including failures |
| `GET /v1/acquisitions/{id}` | Retained normalized result and error |
| `POST /v1/acquisitions/{id}/retry` | New attempt for a failed acquisition; preserve prior failure |
| `POST /v1/acquisitions/{id}/handoff` | Operator reports `queued` + document ID, or `failed` + error |
| `GET /healthz`, `GET /ready` | Process health and writable state-store readiness |

Expected failures return explicit non-success HTTP statuses and retain an
acquisition ID/error. Interrupted fetches become failed/retryable after 60
seconds. Upload retries are separate from fetch retries. Handoff status is
operator-reported submission status, not proof that Lighthouse finished indexing.
No background crawling or automatic recursive retries run.

The acquisition API has **no public authentication layer**: keep it loopback-only
or private behind an explicit operator port-forward. The separate connector API
requires the private service token. Do not publish an ingress or expose either
API to untrusted clients. Stored URLs/content may be sensitive; avoid URLs
containing credentials in query parameters and keep the state directory private.

## Enforced acquisition boundary

- HTTPS, standard port 443, no embedded credentials/fragments/control characters.
- Resolve all A/AAAA answers with a bounded subprocess; refuse the entire set
  if any address is private, loopback, link-local, multicast, reserved,
  IPv4-mapped/transition-range or a known metadata service.
- Connect directly to a validated numeric IP. TLS SNI and certificate hostname
  verification retain the original hostname; there is no second DNS lookup.
- If connection establishment fails, try the next address from the validated
  DNS snapshot, sharing the remaining total deadline across candidates. This
  supports IPv4-only pods receiving public IPv6 answers. TLS errors and
  response/content refusals do not trigger fallback.
- Revalidate each redirect, including relative redirects; maximum three hops.
- Maximum 1 MiB response/normalized document, 20-second total acquisition
  deadline including DNS and redirects, two concurrent acquisitions per process,
  and 8192-byte incoming request bodies. A socket shutdown enforces the deadline
  even on a slow-drip response.
- Accept only UTF-8 `text/plain`, `text/markdown`, `text/html`. Refuse compressed
  transfer content, oversized declared/streamed bodies and empty/invalid text.
- No ambient proxies, cookies, authorization headers or backing-store credentials
  go to public origins. No headless browser or service-account token is needed.

Production uses Infrastructure's retained `trawler-acquisitions` PVC in
`marina-fetch`: 2 GiB, `local-path`, `ReadWriteOnce`, mounted by Fleet at
`/var/lib/trawler`. The single replica uses `Recreate` and `fsGroup: 65532`.
The journal survived a verified pod replacement with both migrated and newly
created success/failure records. Storage is node-local, not replicated; the
capacity request is not a hard quota and automatic retention is not implemented.
See the [storage and recovery runbook](../Infrastructure/docs/runbooks/trawler-storage.md).
The current SQLite workload disables service-account token mounting and receives
no backing-store credentials. A PostgreSQL deployment needs its own protected
database credentials. Keep the acquisition API private; do not add a public
ingress.

## Validation

`python -m pytest` runs the isolated boundary, operational API and handoff tests.
PostgreSQL-specific tests require `TRAWLER_TEST_DATABASE_URL` pointing to an
isolated test database whose role can create and drop test schemas; otherwise
they are skipped. Never use a production database for tests.
The connector API lifecycle, authentication, credential rotation and ambiguous
call handling run against both SQLite and PostgreSQL. PostgreSQL coverage also
includes acquisition retry/handoff persistence, concurrent call deduplication
and guarded SQLite migration.

On 2026-12-02, 110 tests passed with an isolated PostgreSQL 17 instance and a
non-superuser application role. The repository Dockerfile also built on ARM64.
That container passed a real public HTTPS acquisition, private-target rejection
and authenticated connector management through a certificate-verified HTTPS
test endpoint. A synthetic database was dumped, age-encrypted, decrypted on the
independent Orange Pi and restored into a separate database. All acquisition,
encrypted-credential and call-record rows matched; credential decryption, owner
isolation and retained call results worked after restarting the container
against the restored database. The test used disposable credentials and
removed its containers, databases and plaintext artifacts. External MCP
execution is mocked in the API regression suite; this is not live
Lighthouse/Chartroom or production acceptance, and no production release was
resumed by these tests.

`tests/integration_lighthouse.py` is an explicit sibling-repository integration
check (not collected by the standalone suite). From this repo, using the
Lighthouse development environment:

```powershell
@'
import sys, pytest
sys.path[:0] = [r"..\lighthouse\src", r"..\lighthouse\tests", r"src"]
raise SystemExit(pytest.main(["-p", "conftest", "tests/integration_lighthouse.py", "-q"]))
'@ | ..\lighthouse\.venv\Scripts\python.exe -
```

This tests the real Lighthouse multipart route, migrations, worker, cited search,
answer contract and exact-content upload retry with repository model/vector/
object-store test doubles. Set `TRAWLER_PUBLIC_CAPTURE` to a JSON serialization
of `dataclasses.asdict(fetch_url(...))` to run it with captured real public
content. A verified Linux HTTPS fetch of `https://example.com/` and its subsequent
Lighthouse ingestion/citation check passed locally. Windows Python's CA store
rejected that site's certificate on this workstation; verification was not
disabled. The promoted production workload passed public acquisition, private-target
refusal, no-service-account-token and retained-storage checks. The official Foundry
guide also passed authenticated operator handoff, indexing, repeat-upload
deduplication and MARINA cited retrieval. A deliberately rejected session recorded
a failed handoff; retry with a valid session reused the acquisition and returned
the same Ready/version-1 document. Chartroom source inspection passed. Broader
answer completeness and numbered-step presentation are Lighthouse follow-ups;
the accepted answer path selects source quotations rather than writing summaries.