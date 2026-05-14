# C4 Service Analysis Skills (Sample)

The full description is in a [separate article](https://medium.com/@ondrej-popelka/documenting-architecture-of-a-mid-size-chaos-f75695f04990).

This repository contains a small set of [Agent Skills](https://www.anthropic.com/news/skills)
that guide an LLM agent through analyzing a backend service and extracting its
dependencies into a [C4 architecture model](https://c4model.com/) expressed in
[Structurizr DSL](https://docs.structurizr.com/dsl).

The skills are **anonymized samples** derived from an internal version used on
a real multi-service platform. The structure, scan steps, and modelling
conventions are intact; the specific service names, resource IDs, and class
namespaces have been replaced with generic placeholders. The point is to show
*what kind of information* a skill of this shape captures, not the information
itself.

## What the skills do

Given a single backend service repository, the skills walk an agent through
producing three artifacts that slot into a larger C4 model:

- `<service>.md` -- a findings report (deployed components, inter-service
  dependencies, named cloud resources, unresolved items, notes)
- `<service>.dsl` -- inter-service relationships, included inside the platform
  software-system block
- `<service>-external.dsl` -- named cloud-resource relationships, included at
  the top level of the model

The model produced is "idealized": it includes relationships to the named
resource instances on all three cloud providers (AWS / Azure / GCP) even
though any given stack only runs on one of them.

## Inputs assumed

Each scan reads four repositories:

| Variable | What it points to |
|---|---|
| `{C4_DIR}` | The C4 model repository (where outputs are written) |
| `{INFRASTRUCTURE_DIR}` | The infrastructure / Terraform repository |
| `{K8S_STACKS_DIR}` | The kubernetes-stacks (Helm) repository |
| `{SERVICE_DIR}` | The service repository being scanned |

## Layout

```
analyze-service/          -- common steps (Terraform, Helm, output format,
                             model/view updates, DSL scoping rules,
                             messaging patterns A and B)
analyze-service-go/       -- language-specific Step 3 for Go services
                             (monorepo DI scopes, single-binary components,
                             flat Terraform module case)
analyze-service-php/      -- language-specific Step 3 for PHP services
                             (services.yaml, ServiceClient methods,
                             Messenger consumers)
analyze-service-python/   -- language-specific Step 3 for Python services
                             (HTTP clients, URL-derivation patterns,
                             cloud library imports)
```

The common skill is always read first; the language-specific skill handles
Step 3 (source scan) for its language.

## Status

Reference / illustration only. The original skills evolved through repeated
use against a real codebase -- the patterns they encode (Pattern A vs B
queues, application-managed AES vs cloud KMS, single-binary Go components,
DSL component-view scoping, etc.) are the durable parts. Service names and
resource IDs in the originals are not. In either case this is not intended 
to be generally reusable.
