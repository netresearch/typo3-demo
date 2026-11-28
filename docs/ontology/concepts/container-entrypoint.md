---
type: Instance Component
title: "Container entrypoint"
description: "docker/web/entrypoint.sh: run by the web container on every start; writes the TYPO3 settings, syncs fileadmin and seeds records that the extension seed cannot hold."
status: draft
timestamp: 2026-11-28
---

# Definition

The container entrypoint is `docker/web/entrypoint.sh`, the `ENTRYPOINT` of the container image. Only the service `web` runs it: every other application service sets its own `entrypoint:` in `compose.yml` and starts after `web` is healthy. On every start it waits for the database, writes `settings.php` and `additional.php` (among them the Valkey cache backends), syncs the files of the seed data into the fileadmin volume and runs `extension:setup`. It also writes records to the database: on the first boot the extension seed, and on every start the records whose tables only `extension:setup` creates, such as the A2A server role of nr-llm, the index configuration of nr-ai-search, contexts, prompt snippets and categories.

# Not to be confused with

- The extension seed (`data/seed-extensions.sql`), which the entrypoint applies on the first boot and every deploy applies again.

# Neighbours

Generated from the relation tables by `check-ontology.py --write-diagrams`. A solid arrow is an asserted relation, a dotted arrow a hypothesis; a slanted box is a file of the repository.

```mermaid
flowchart LR
  c["Container entrypoint"]
  n1[/"docker/web/entrypoint.sh"/]
  n2["Container image"]
  n3["Cache"]
  n4["Database"]
  n5["Extension seed"]
  n6["netresearch/nr-ai-search"]
  n7["netresearch/nr-llm"]
  n8["Seed data"]
  c -->|"implementedBy"| n1
  c -->|"partOf"| n2
  c -->|"uses"| n3
  c -->|"uses"| n4
  c -->|"uses"| n5
  c -->|"uses"| n6
  c -->|"uses"| n7
  c -->|"uses"| n8
  classDef focus fill:#2F99A4,stroke:#15585E,color:#ffffff
  class c focus
```

# Relations

| Relation | Target | Evidence file | Evidence text | Status |
|---|---|---|---|---|
| `implementedBy` | `docker/web/entrypoint.sh` | `docker/web/Dockerfile` | `ENTRYPOINT ["/entrypoint.sh"]` | asserted |
| `partOf` | [Container image](container-image.md) | `docker/web/Dockerfile` | `COPY docker/web/entrypoint.sh /entrypoint.sh` | asserted |
| `uses` | [Database](database.md) | `docker/web/entrypoint.sh` | `until MYSQL_PWD="${MARIADB_PASSWORD:-typo3}" mariadb` | asserted |
| `uses` | [Cache](cache.md) | `docker/web/entrypoint.sh` | `'hash' => [ 'backend' => \TYPO3\CMS\Core\Cache\Backend\RedisBackend::class, 'options' => [ 'hostname' => 'valkey',` | asserted |
| `uses` | [Seed data](seed-data.md) | `docker/web/entrypoint.sh` | `if [ -d /seed/fileadmin ]; then` | asserted |
| `uses` | [Extension seed](extension-seed.md) | `docker/web/entrypoint.sh` | `--default-character-set=utf8mb4 < /var/www/data/seed-extensions.sql` | asserted |
| `uses` | [netresearch/nr-llm](extensions/nr-llm.md) | `docker/web/entrypoint.sh` | `INSERT INTO tx_nrllm_a2a_client` | asserted |
| `uses` | [netresearch/nr-ai-search](extensions/nr-ai-search.md) | `docker/web/entrypoint.sh` | `vendor/bin/typo3 nr-ai-search:index:remove-legacy-page-chunks` | asserted |

# Notes

- The records that the entrypoint writes are not in `data/seed-extensions.sql` because their tables or columns exist only after `extension:setup`; a change of such a record is made in `docker/web/entrypoint.sh`.
- No relation from the application container to the entrypoint: `web` runs it as the image default, so `compose.yml` has no line for it. The relation runs through the container image.
