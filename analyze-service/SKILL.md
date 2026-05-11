---
name: analyze-service
description: >
  Common steps for analyzing any platform service (PHP, Python, Go, or other) to
  extract its inter-service dependencies and external infrastructure dependencies
  for use in C4 architecture modeling.
  Use this skill as the base for any service dependency scan. It covers Terraform
  infra_secrets, Helm templates, output file format, and model/view/container
  updates. Language-specific source scanning (Step 3) is handled by a companion
  skill -- read that after completing Steps 0-2 here.
---

# Analyze Platform Service -- Common Steps

Extracts two categories of dependencies for a named platform service:
1. **Inter-service dependencies** -- which other platform containers this service calls
2. **Named cloud resource dependencies** -- which specific cloud resource instances it uses

Produces three output files in `{C4_DIR}/l3/`:
- `<service-name>.md` -- findings report
- `<service-name>.dsl` -- inter-service relationships (included inside platform block)
- `<service-name>-external.dsl` -- named cloud resource relationships (included at top level of model block)

The model produced is "idealized" -- in reality each service is deployed on one cloud
provider at a time, but the idealized service has relationships to all named resource
instances it uses. Resource instances are cloud-specific -- `kms-key-shared-aws`,
`kms-key-shared-azure`, and `kms-key-shared-gcp` are three distinct resources
even though they serve the same logical purpose.

---

## Configuration -- ask the user before proceeding

**Before starting any scan, ask the user to provide the following four directory paths:**

| Variable | What it points to |
|---|---|
| `{C4_DIR}` | Root of the C4 model repository |
| `{INFRASTRUCTURE_DIR}` | Root of the infrastructure (Terraform) repository |
| `{K8S_STACKS_DIR}` | Root of the kubernetes-stacks (Helm) repository |
| `{SERVICE_DIR}` | Root of the service repository being scanned |

The service name (`SERVICE_NAME`) is derived from the last path segment of `{SERVICE_DIR}`.

Derived paths used throughout this skill:
- Per-service Terraform module: `{INFRASTRUCTURE_DIR}/terraform/modules/app-{SERVICE_NAME}/`
- Stack-level Terraform: `{INFRASTRUCTURE_DIR}/terraform/{cloud}/stage-prod/`
- Helm templates: `{K8S_STACKS_DIR}/apps/{SERVICE_NAME}/templates/`
- Named resource registry: `{C4_DIR}/l3/cloud-resources.dsl`
- Service-specific knowledge: `{C4_DIR}/service-knowledge.md`

---

## Structurizr DSL scoping rules (CRITICAL)

A component view's `include *` only pulls in elements **within the same
`softwareSystem` block** that are directly related to components in scope.
Named cloud resources (top-level softwareSystems) must therefore be added with
explicit `include <resource-id>` lines in the component view.

### How to classify each dependency type

| Dependency type | Where modelled | Where relationship | Appears on |
|---|---|---|---|
| Platform container | inside `platform` system | `<n>.dsl` inside platform | L2, L3 |
| Self-hosted infra (e.g. shared DB cluster) | inside `platform` as container | `<n>.dsl` inside platform | L2, L3 |
| Named cloud resource | top-level `softwareSystem` | `<n>-external.dsl` top level | L3 (explicit include) |
| Cloud vendor aggregate | top-level `softwareSystem` | `model.dsl` L1 only | L1 only |

Relationship sources must always be **component IDs**, never the container ID.

---

## Step 0 -- Load service-specific knowledge

Read `{C4_DIR}/service-knowledge.md`. It has two sections:

1. **Per-service entries** -- known ENV mappings and structural notes per service.
2. **Architecture-wide conventions** -- modelling decisions (DB collapse across
   clouds, application-managed encryption rules, observability tooling, shared vs
   service-owned keys, fan-out patterns, etc.). Always read this section in full.

Also read `{C4_DIR}/l3/cloud-resources.dsl` to know which named resource instances
already exist. Reuse existing IDs; add new ones as needed.

---

## Step 1 -- Terraform: identify named resource instances

Two-part: per-service module (what types of resources) + stack-level wiring
(which named instance the service receives).

### Sources of truth -- read these only

- `{INFRASTRUCTURE_DIR}/terraform/modules/app-{SERVICE_NAME}/{aws,azure,gcp}/*.tf`
- `{INFRASTRUCTURE_DIR}/terraform/{cloud}/stage-prod/app_{SERVICE_NAME}.tf`
- `{K8S_STACKS_DIR}/apps/{SERVICE_NAME}/values.yaml` and `templates/`
- `{C4_DIR}/service-knowledge.md`

**Never use as source of truth:** `.env*`, `docker-compose*.yml`, `provisioning/local/`,
Dockerfile env defaults. These are dev/CI fixtures and can hide or fabricate prod wiring.
If an ENV variable is referenced in code, resolve it from the per-service Terraform
module. If not found there, mark UNRESOLVED -- never back-fill from `.env.local`.

### Messenger transport pattern -- two topologies

**Pattern A -- Internal queue (service-owned):** the service creates its own queue and
both publishes and consumes from it. No upstream topic. No other service is publisher.
Naming: `sqs-queue-{service}-messages`, `servicebus-queue-{service}-messages`,
`pubsub-topic-{service}-messages`.

**Pattern B -- Fan-out subscription:** the service creates its own queue/subscription,
but it receives messages fanned out from another service's per-cloud topic via a
subscription resource (`aws_sns_topic_subscription`, `azurerm_eventgrid_event_subscription`,
`google_pubsub_subscription`). The queue is still service-owned -- on Azure it lives in
the **consumer's** Service Bus namespace, not the publisher's.

For Pattern B, model both layers in the DSL:
- Layer 1: consumer component -> service-owned queue
- Layer 2: service-owned queue -> upstream topic (`subscribed via ...`)

### Stack-level wiring -- common named resource categories

Look in `app_{SERVICE_NAME}.tf` for module arguments to resolve named instances:

| Argument pattern | Named instance category |
|---|---|
| `mysql_config = local.<purpose>_mysql_config` | `mysql-instance-<purpose>` |
| `pgsql_db_credentials = module.postgresql[0]...` | shared `postgresql-instance` (cloud-neutral) |
| `*_kms_*` per cloud | `kms-key-<purpose>-aws/azure/gcp` (three distinct instances) |
| `azure_open_ai_*` | `azure-openai-<purpose>` |
| Service-owned bucket | `s3-bucket-{service}`, `abs-{service}`, `gcs-{service}` |

In `-external.dsl`, always write all three cloud variants for cloud-specific resources:

```dsl
<component-id> -> kms-key-shared-aws   "<purpose> on AWS stacks"
<component-id> -> kms-key-shared-azure "<purpose> on Azure stacks"
<component-id> -> kms-key-shared-gcp   "<purpose> on GCP stacks"
```

If the resource is not yet in `cloud-resources.dsl`, add it with appropriate
`tags "CloudResource" "<Cloud>" "<Type>"`.

**Skip:** observability sidecars (e.g. metrics agent) -- platform-wide implicit
dependencies are never modelled per-component. **Application-managed encryption**
(AES keys handled by the app itself) is never modelled as a cloud KMS resource --
see service-knowledge.md.

---

## Step 2 -- Helm templates (deployed components)

Read all `.yaml` files in `{K8S_STACKS_DIR}/apps/{SERVICE_NAME}/templates/`.

| `kind` | Include? |
|---|---|
| `Deployment`, `CronJob`, `StatefulSet`, `DaemonSet`, meaningful CRDs | Yes |
| `Job` with `helm.sh/hook` annotation | No (deploy-time only) |
| `Service`, `Ingress`, `ConfigMap`, `Secret`, `PodDisruptionBudget` | No |

When a template uses `range` over a values list, all instances collapse into
**one C4 component**, named from a stable label.

---

## Step 3 -- Source scan (inter-service dependencies)

**Language-specific. Read the appropriate companion skill:**
- PHP -> `{C4_DIR}/skills/analyze-service-php/SKILL.md`
- Python -> `{C4_DIR}/skills/analyze-service-python/SKILL.md`
- Go -> `{C4_DIR}/skills/analyze-service-go/SKILL.md`

---

## Step 4 -- Output

### 4a. `<service-name>.md` -- findings report

```markdown
# <SERVICE_NAME> -- dependency analysis

## Deployed components
- `<component-id>` (Deployment|CronJob|...): <description>

## Inter-service dependencies
- `<component-id>` -> `<container-id>`: <reason>

## Named cloud resource dependencies
| Resource ID | Type | Shared with | Evidence |
|---|---|---|---|

## New resources added to cloud-resources.dsl
## Unresolved
## Notes
```

### 4b. `<service-name>.dsl` -- inter-service relationships

Included inside the `platform { }` block. For Pattern B consumers, add an
async `<consumer-component> -> <publisher-container>` relationship here.

### 4c. `<service-name>-external.dsl` -- named cloud resource relationships

Included at top level of `model { }`. Contains the per-cloud queue/KMS/DB/bucket
relationships and (for Pattern B) the layer-2 subscription relationships.

---

## Step 5 -- Update model.dsl, views.dsl, and containers.dsl

- Add `!include ../l3/<service-name>.dsl` inside `platform { }` in model.dsl
- Add `!include ../l3/<service-name>-external.dsl` at top level of `model { }`
- Add components to containers.dsl with language and status tags
- Add an L3 component view in views.dsl, listing only the resource IDs this
  service actually uses. For Pattern B, include both service-owned queues AND
  upstream publisher topics.

---

## Scope notes

- Only report what is explicitly present in sources or service-knowledge files. Do not infer.
- If a source file is missing, note it and continue.
