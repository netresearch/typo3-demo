---
type: Instance Component
title: "Application container"
description: "The web, worker and scheduler services, all started from the one image of this repository."
status: draft
timestamp: 2026-11-28
---

# Definition

The application containers are the services `web`, `worker`, `chat-worker`, `chat-cleanup`, `social-publish`, `vector-compact`, `scheduler` and `alt-text-batch`. All of them start from the container image of this repository with different commands.

# Neighbours

Generated from the relation tables by `check-ontology.py --write-diagrams`. A solid arrow is an asserted relation, a dotted arrow a hypothesis; a slanted box is a file of the repository.

```mermaid
flowchart LR
  c["Application container"]
  n1["Cache"]
  n2["Container image"]
  n3["Database"]
  n4["netresearch/nr-ai-search"]
  n5["netresearch/nr-llm"]
  n6["netresearch/nr-mcp-agent"]
  n7["netresearch/nr-repurpose"]
  n8["TYPO3 demo instance"]
  n9["Proxy"]
  c -->|"uses"| n1
  c -->|"uses"| n2
  c -->|"uses"| n3
  c -->|"uses"| n4
  c -->|"uses"| n5
  c -->|"uses"| n6
  c -->|"uses"| n7
  n8 -->|"uses"| c
  n9 -->|"uses"| c
  classDef focus fill:#2F99A4,stroke:#15585E,color:#ffffff
  class c focus
```

# Relations

| Relation | Target | Evidence file | Evidence text | Status |
|---|---|---|---|---|
| `uses` | [Container image](container-image.md) | `compose.yml` | `dockerfile: docker/web/Dockerfile` | asserted |
| `uses` | [Database](database.md) | `compose.yml` | `db-init: condition: service_completed_successfully` | asserted |
| `uses` | [Cache](cache.md) | `compose.yml` | `valkey: condition: service_healthy` | asserted |
| `uses` | [netresearch/nr-ai-search](extensions/nr-ai-search.md) | `compose.yml` | `vendor/bin/typo3 nr-ai-search:vektor:compact` | asserted |
| `uses` | [netresearch/nr-mcp-agent](extensions/nr-mcp-agent.md) | `compose.yml` | `vendor/bin/typo3 ai-chat:worker` | asserted |
| `uses` | [netresearch/nr-repurpose](extensions/nr-repurpose.md) | `compose.yml` | `vendor/bin/typo3 nr_repurpose:publish-due` | asserted |
| `uses` | [netresearch/nr-llm](extensions/nr-llm.md) | `compose.yml` | `vendor/bin/typo3 nrllm:editor-action:batch set_file_alternative_text` | asserted |

# Notes

- The rows to the database and the cache cite the `depends_on` block of `web`: it starts after `db-init` has created the database and after Valkey is healthy. The other services start after `web` is healthy. All application services start from the image that `compose.yml` builds from `docker/web/Dockerfile`; only `web` runs the container entrypoint, the others set their own `entrypoint:`.
- The rows to the extensions cite the command of one service each: `vector-compact` (nr-ai-search), `chat-worker` (nr-mcp-agent), `social-publish` (nr-repurpose) and `alt-text-batch` (nr-llm). `worker` also consumes the `nr_ai_search` transport, and `chat-cleanup` runs `ai-chat:cleanup` of nr-mcp-agent.
