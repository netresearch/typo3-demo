---
type: Instance Component
title: "Demo account"
description: "The backend accounts of the demo, among them the admin nr_admin and the AI editor redakteur_ki with a small AI budget."
status: draft
timestamp: 2026-11-28
---

# Definition

The demo accounts are backend users in the database. The admin `nr_admin` comes from the seed data, the editors from the extension seed. `nr_admin` is the administrator. `redakteur_ki` is a non-admin editor with the AI Tasks module and a small AI budget; the module and the Cowriter dialog show its own usage. The other demo editors have no password and are entered through "Switch to user".

# Neighbours

Generated from the relation tables by `check-ontology.py --write-diagrams`. A solid arrow is an asserted relation, a dotted arrow a hypothesis; a slanted box is a file of the repository.

```mermaid
flowchart LR
  c["Demo account"]
  n1["Extension seed"]
  n2["Database"]
  n3["netresearch/nr-llm"]
  n4["netresearch/nr-repurpose"]
  c -->|"derivedFrom"| n1
  c -->|"uses"| n2
  c -->|"uses"| n3
  c -->|"uses"| n4
  classDef focus fill:#2F99A4,stroke:#15585E,color:#ffffff
  class c focus
```

# Relations

| Relation | Target | Evidence file | Evidence text | Status |
|---|---|---|---|---|
| `uses` | [netresearch/nr-repurpose](extensions/nr-repurpose.md) | `data/seed-extensions.sql` | `SET subgroup = '3', groupMods = 'web_nrrepurpose', custom_options = ''` | asserted |
| `uses` | [netresearch/nr-llm](extensions/nr-llm.md) | `data/seed-extensions.sql` | `max_cost_per_month = 0.5000, is_active = 1, hidden = 0, deleted = 0 WHERE uid = 9304 AND be_user = 1000;` | asserted |
| `uses` | [Database](database.md) | `.github/workflows/reset-be-admin.yml` | `INSERT INTO be_users (pid, username, password, admin, tstamp, crdate)` | asserted |
| `derivedFrom` | [Extension seed](extension-seed.md) | `data/seed-extensions.sql` | `WHERE uid = 1000 AND username = 'redakteur_ki' AND admin = 0` | asserted |
