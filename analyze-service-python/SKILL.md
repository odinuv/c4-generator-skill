---
name: analyze-service-python
description: >
  Language-specific Step 3 for analyzing a platform Python service.
  Use this skill together with analyze-service (the common skill). Read
  {C4_DIR}/skills/analyze-service/SKILL.md first and complete Steps 0-2
  before applying this step.
---

# Analyze Python Service -- Step 3: Source Scan

**Prerequisite:** Complete Steps 0-2 from the common skill at
`{C4_DIR}/skills/analyze-service/SKILL.md`.

---

## Step 3 -- Python source (inter-service dependencies)

Python services have no central DI config equivalent to `services.yaml`. Scan
the source directly for the patterns below. Read all `.py` files under
`{SERVICE_DIR}/src/` (or the top-level package if `src/` is absent).

### 3a. Hub-service Storage API client

| Pattern | Container ID |
|---|---|
| `from platform_hub.client import Client` / `platform_hub.client.Client(url, token)` | `hub-service` |
| `STORAGE_API_URL` env var consumed directly | `hub-service` |

### 3b. Hub-service Admin API client

| Pattern | Container ID |
|---|---|
| Custom client wrapping `/manage/` endpoints (look for an admin-token header or `manage/...` paths) | `hub-service` |
| `ADMIN_API_URL` or equivalent env var | `hub-service` |

The Admin API is served by the same hub-service container as the Storage API.

### 3c. URL derivation patterns (CRITICAL -- easy to miss)

Python services sometimes construct inter-service URLs programmatically rather
than reading them from ENV. Always search for string manipulation on known
base URLs:

| Pattern | Target |
|---|---|
| `re.sub(r"hub\.", "queue.", url)` or `url.replace("hub.", "workspaces.")` | derived from the substituted subdomain |
| Any substitution of a known service hostname within a stack base URL | identify the target from the new subdomain |

These patterns are invisible to ENV-only scanning and require reading source.

### 3d. Direct HTTP client usage

When a service constructs HTTP calls without a typed client, identify the
target from the URL or ENV key it reads:

| ENV key pattern | Container ID |
|---|---|
| `STORAGE_API_URL` | `hub-service` |
| `JOB_QUEUE_API_URL` | `job-queue` |
| `WORKSPACES_API_URL` | `workspaces` |
| `*_API_URL` / `*_SERVICE_URL` (other patterns) | UNRESOLVED |

### 3e. Third-party library imports (cloud / AI)

Import detection identifies the **resource category** the service touches; it
does NOT give you the named instance ID. The actual `kms-key-*`, `s3-bucket-*`,
`sqs-queue-*`, etc. ID always comes from Step 1 Terraform findings (cross-checked
against `{C4_DIR}/l3/cloud-resources.dsl`). Treat this table as a cross-check:
if an import is present but Step 1 found no matching Terraform resource, mark
UNRESOLVED rather than inventing a relationship (the code path may be guarded
or dead).

| Import | Resource category | How to resolve the named instance |
|---|---|---|
| `boto3.client('s3')` / `azure.storage.blob.BlobServiceClient` / `google.cloud.storage.Client` | `S3` / `ABS` / `GCS` | Look up the bucket in Step 1 Terraform. Service-owned vs shared rule lives in service-knowledge.md. |
| `boto3.client('kms')` / `google.cloud.kms` | `KMS` | Look up the key in Step 1 Terraform; typically a shared key or service-owned `kms-key-{service}-{cloud}`. |
| `boto3.client('sqs')` | `SQS` / `Queue` | Look up the queue in Step 1 Terraform. Distinguish Pattern A vs Pattern B per the common skill. |
| `langchain_openai.AzureChatOpenAI` / `openai.AzureOpenAI` | `OpenAI` / `AI` | Look up the deployment in `cloud-resources.dsl`. |
| `elasticsearch.Elasticsearch` | self-hosted container | Multiple internal instances may exist -- pick the one matching the consuming service. Relationship in `.dsl` not `-external.dsl`. |

### 3f. values.yaml -- appSecrets URL hints

Read `{K8S_STACKS_DIR}/apps/{SERVICE_NAME}/values.yaml`. Cross-check with
`{C4_DIR}/service-knowledge.md` for known mappings. Mark UNRESOLVED if target
not confirmed.

---

Continue with Step 4 from the common skill.
