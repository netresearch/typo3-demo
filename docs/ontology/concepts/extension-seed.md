---
type: Instance Component
title: "Extension seed"
description: "data/seed-extensions.sql and data/seed-falkenquell.sql: demo records, dashboards, landing-page templates, demo editors and nr-llm records, applied again on every deploy."
status: draft
timestamp: 2026-11-28
---

# Definition

The extension seed is `data/seed-extensions.sql` with `data/seed-falkenquell.sql`. It holds the records the extensions need on the demo: the landing-page templates, the dashboards, the demo editors (`redakteur_entwurf`, `redakteur_repurpose`, `redakteur_ki`) and the nr-llm records. `make seed-extensions` applies it idempotently, and `make update`, which the deployment runs, calls it on every deploy. The rule holds per column. A value that the file writes with `UPDATE` or `ON DUPLICATE KEY UPDATE` reaches the live database with the next deploy. A value that it writes only in an `INSERT IGNORE` statement reaches only a database that lacks the row, so a changed value there stays unchanged on the live instance. `data/seed-falkenquell.sql` holds only `INSERT IGNORE` statements.

# Not to be confused with

- The seed data (`data/db.sql.gz`), which is imported only into an empty database.
- The records the container entrypoint writes on start (`docker/web/entrypoint.sh`), which cannot be in this file, mostly because their tables exist only after `extension:setup`.

# Neighbours

Generated from the relation tables by `check-ontology.py --write-diagrams`. A solid arrow is an asserted relation, a dotted arrow a hypothesis; a slanted box is a file of the repository.

```mermaid
flowchart LR
  c["Extension seed"]
  n1[/"data/seed-extensions.sql"/]
  n2["Container image"]
  n3["netresearch/nr-ai-search"]
  n4["netresearch/nr-landingpage"]
  n5["netresearch/nr-llm"]
  n6["netresearch/nr-repurpose"]
  n7["netresearch/nr-vault"]
  n8["Demo account"]
  n9["Container entrypoint"]
  n10["Deployment"]
  c -->|"implementedBy"| n1
  c -->|"partOf"| n2
  c -->|"uses"| n3
  c -->|"uses"| n4
  c -->|"uses"| n5
  c -->|"uses"| n6
  c -->|"uses"| n7
  n8 -->|"derivedFrom"| c
  n9 -->|"uses"| c
  n10 -->|"uses"| c
  classDef focus fill:#2F99A4,stroke:#15585E,color:#ffffff
  class c focus
```

# Relations

| Relation | Target | Evidence file | Evidence text | Status |
|---|---|---|---|---|
| `implementedBy` | `data/seed-extensions.sql` | `Makefile` | `for seed in data/seed-extensions.sql data/seed-falkenquell.sql; do` | asserted |
| `partOf` | [Container image](container-image.md) | `docker/web/Dockerfile` | `COPY data/seed-*.sql data/` | asserted |
| `uses` | [netresearch/nr-llm](extensions/nr-llm.md) | `data/seed-extensions.sql` | `SELECT 'SEED-PROBLEM: tx_nrllm_user_budget 9304 for redakteur_ki (be_user 1000) missing, foreign or inactive'` | asserted |
| `uses` | [netresearch/nr-landingpage](extensions/nr-landingpage.md) | `data/seed-extensions.sql` | `SEED-PROBLEM: tx_nrlandingpage_domain_model_template ` | asserted |
| `uses` | [netresearch/nr-vault](extensions/nr-vault.md) | `data/seed-extensions.sql` | `SEED-PROBLEM: be_users 989 nr_vault_auditor` | asserted |
| `uses` | [netresearch/nr-repurpose](extensions/nr-repurpose.md) | `data/seed-extensions.sql` | `SEED-PROBLEM: be_users 998 redakteur_repurpose` | asserted |
| `uses` | [netresearch/nr-ai-search](extensions/nr-ai-search.md) | `data/seed-extensions.sql` | `SEED-PROBLEM: be_users 990 nr_ai_search_technical` | asserted |

# Notes

- The image carries a copy of both files in `data/`. On the first boot the container entrypoint applies its copy of `data/seed-extensions.sql`; `data/seed-falkenquell.sql` reaches the database only through `make seed-extensions`. A deploy runs `make seed-extensions` with the files of the host's checkout, which Deploy (Update) fast-forwards to the commit it rolls out.
- The nr-llm records the file seeds are concepts of the nr-llm bundle: the AI budgets of the demo editors, among them the small budget of `redakteur_ki`, are [user budgets](https://github.com/netresearch/t3x-nr-llm/blob/main/docs/ontology/concepts/user-budget.md), and the skills with their sources and approvals are [skills](https://github.com/netresearch/t3x-nr-llm/blob/main/docs/ontology/concepts/skill.md).
