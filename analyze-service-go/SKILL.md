---
name: analyze-service-go
description: >
  Language-specific Step 3 for analyzing a Go service in the platform's
  go-services monorepo. Use this skill together with analyze-service (the
  common skill). Read {C4_DIR}/skills/analyze-service/SKILL.md first and
  complete Steps 0-2 before applying this step. Not for standalone Go
  services with a different dependency-injection structure.
---

# Analyze Go Service -- Step 3: Source Scan

**Prerequisite:** Complete Steps 0-2 from the common skill at
`{C4_DIR}/skills/analyze-service/SKILL.md`.

---

## Monorepo conventions

All services under `go-services/services/` share a common dependency injection
framework defined in `go-services/internal/dependencies/`. Understanding this
framework is the key to reading Go service dependencies correctly.

---

## Step 3 -- Go source (inter-service dependencies)

### 3a. Read the service scope hierarchy

Start at `{SERVICE_DIR}/internal/dependencies/dependencies.go`. Look for which
scope interfaces it embeds:

| Embedded interface | What it means |
|---|---|
| `BaseScope` | Logger, process, telemetry only -- no inter-service HTTP calls |
| `PublicScope` | Calls the central hub-service API index on startup (via a `*_HUB_API_HOST` env var) |
| `ProjectScope` | Verifies tokens per-request against the hub-service -- implies a hub-service call too |

Either `PublicScope` or `ProjectScope` maps to a `-> hub-service` relationship.

Also check `{SERVICE_DIR}/internal/dependencies/service.go` -- the constructor
shows which scopes are actually instantiated and which ENV keys are used.

### 3b. config/config.go -- identify ENV-based dependencies

Read `{SERVICE_DIR}/config/config.go`. This file uses `envconfig` with a
service-specific `EnvPrefix`. Inter-service dependencies appear as typed
config fields:

| Field type / name pattern | Dependency | Notes |
|---|---|---|
| `HubAPIHost` / `STORAGE_API_HOST` | `hub-service` | Used by Public/Project scopes |
| `Database sqlhelper.DB` | `postgresql-instance` | Shared Postgres |
| `Encryption.AES` / `ENCRYPTION_PROVIDER=aes` | **NOT cloud KMS** | Application-managed AES -- do NOT model as cloud resource |

**Critical:** `ENCRYPTION_PROVIDER=aes` means the service uses application-managed
AES encryption, NOT cloud KMS. Do not add a KMS relationship -- see
"Application-managed encryption" in `{C4_DIR}/service-knowledge.md`.

### 3c. Infer components from Helm deployment args

Go services often run a **single binary** with the component selected via
command-line `args` in the Deployment spec:

```yaml
command: [ "/app/service" ]
args: [ "api" ]         # -> component: <service>-api
args: [ "worker" ]      # -> component: <service>-worker
args: [ "coordinator" ] # -> component: <service>-coordinator
```

Each distinct binary or `args` value = one C4 component. The `cmd/` directory
in the service source mirrors this structure (`cmd/api/`, `cmd/worker/`, ...).

### 3d. Single Terraform module variant -- check before assuming cloud split

Unlike PHP services, Go services often have a **single Terraform module** with
no `aws/`, `azure/`, `gcp/` subdirectories. This is the case when the service
only uses cross-cloud resources (e.g. shared Postgres injected from a shared
module) and has no cloud-specific resources.

If the module is flat: read `main.tf` directly. The module likely only creates
a K8s namespace and injects DB credentials -- no service-owned cloud resources.
If subdirectories exist, apply the full Step 1 procedure from the common skill.

### 3e. PostgreSQL via shared instance

If `variables.tf` declares `pgsql_db_credentials` and `main.tf` creates a
`kubernetes_secret_v1` with DB-config keys, the database lives on the
**shared `postgresql-instance`** (cloud-neutral). The database name comes from
`app_{SERVICE_NAME}.tf` in the stack-level Terraform. Model as
`<component> -> postgresql-instance` in `-external.dsl`.

### 3f. Direct HTTP calls to other services

For services that make HTTP calls beyond what Public/Project scopes handle:

| Pattern | Dependency |
|---|---|
| Typed config field with `URL` and matching `*_API_URL` env var | identify the target from the field name |
| Constructor like `platform.NewAuthorizedAPI(...)` / `NewPublicAPIFromIndex(...)` | `hub-service` |
| Custom HTTP client pointing at a self-hosted internal service | that service's container ID |

### 3g. Intra-container DB notifications are not inter-service

Some services use PostgreSQL `LISTEN/NOTIFY` for inter-component communication
(e.g. coordinator notifying workers). This is **intra-container** -- all
components connect to the same DB. Model each component's `-> postgresql-instance`
relationship separately, but do not add a relationship between components for
the notification channel.

---

Continue with Step 4 from the common skill.
