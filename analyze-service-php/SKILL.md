---
name: analyze-service-php
description: >
  Language-specific Step 3 for analyzing a platform PHP service.
  Use this skill together with analyze-service (the common skill). Read
  {C4_DIR}/skills/analyze-service/SKILL.md first and complete Steps 0-2
  before applying this step.
---

# Analyze PHP Service -- Step 3: Source Scan

**Prerequisite:** Complete Steps 0-2 from the common skill at
`{C4_DIR}/skills/analyze-service/SKILL.md`.

---

## Step 3 -- PHP source (inter-service dependencies)

### 3a. services.yaml -- ServiceClient method calls

Read `{SERVICE_DIR}/config/services.yaml`. The platform's `ServiceClient`
(or equivalent helper) exposes a typed method per known sibling service.
If `services.yaml` is missing, search `{SERVICE_DIR}/src/` recursively for
the method occurrences.

Map each method to its target container, e.g.:

| Method | Container ID |
|---|---|
| `getHubServiceUrl` | `hub-service` |
| `getJobQueueUrl` | `job-queue` |
| `getWorkspacesUrl` | `workspaces` |
| `getNotifierUrl` | `notifier` |
| `getSecretsVaultUrl` | `secrets-vault` |
| ... | ... |

(The full method-to-container table lives in `{C4_DIR}/service-knowledge.md`.)

### 3b. services.yaml -- ENV-based URL references

| ENV key pattern | Action |
|---|---|
| Internal sidecar loopback URLs | Skip |
| `*_API_URL`, `*_SERVICE_URL`, `*_URL` | Investigate -- mark UNRESOLVED if target unclear |

### 3c. values.yaml -- appSecrets URL hints

Read `{K8S_STACKS_DIR}/apps/{SERVICE_NAME}/values.yaml` for runtime URL
overrides. Cross-check with `{C4_DIR}/service-knowledge.md` for known
mappings. Mark UNRESOLVED if target not confirmed.

### 3d. Direct class instantiation

Identify dependencies from imported library namespaces:

| Class | Dependency | Notes |
|---|---|---|
| `Platform\HubApi\Client` / `Platform\AdminApi\Client` | `hub-service` | Hub Storage/Admin API |
| `Platform\JobQueueClient\*` | `job-queue` | |
| `Platform\WorkspacesApiClient\*` | `workspaces` | |
| `Platform\SecretsClient\*` | `secrets-vault` | |
| `Elastic\Elasticsearch\Client` | self-hosted `<purpose>-elasticsearch` | Relationship goes in `.dsl` not `-external.dsl`. Multiple instances may exist -- pick the one matching the consuming service. |
| `Platform\Encryptor\*` | application-level KMS / Key Vault key | NOT encryption-at-rest. Resolve the actual `kms-key-*` ID from Step 1 Terraform findings -- typically a shared key or service-owned. |

### 3e. Messenger consumers -- inter-service vs self-contained

For each Messenger consumer component (identified in Step 2 by a
`command: messenger:consume <transport>` arg), determine whether the queue
is **inter-service** or **self-contained** by inspecting the Terraform queue
files for that transport (already read in Step 1):

**Inter-service** -- the Terraform creates a subscription to a topic/event
source **owned by another service**, identified by an input variable referencing
that service (e.g. `<other_service>_events_topic_arn`). Add
`<consumer-component> -> <publisher-container> "Receives <event type(s)> (async, via queue)"`
to `<service-name>.dsl`. The queue vendor relationship (SQS / Service Bus /
Pub/Sub) still goes in `-external.dsl`.

**Self-contained** -- the Terraform creates the queue with no external
subscription. The service both publishes and consumes its own messages
internally. Queue vendor relationship in `-external.dsl` only; no
inter-service relationship.

---

Continue with Step 4 from the common skill.
