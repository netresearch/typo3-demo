---
type: Instance Component
title: "Seed data"
description: "The database dump data/db.sql.gz, imported only into an empty database, and the files of data/fileadmin, synced into the fileadmin volume on every start."
status: draft
timestamp: 2026-11-28
---

# Definition

The seed data is the database dump `data/db.sql.gz` and the files in `data/fileadmin`. The dump holds the demo content and the admin account `nr_admin`. The service `db-init` imports it only into a database without tables, so live data always wins. A workflow exports a sanitized dump from the live instance.

The files differ from the dump: the image carries them in `/seed/fileadmin`, and the container entrypoint syncs them into the fileadmin volume on every start, not only into an empty one. It adds every file the volume lacks and never overwrites a file uploaded through the backend, except in the directories the repository owns (the extension icons, images and diagrams and `user_upload/repurpose`): those it refreshes outright, so a changed file there reaches the live instance with the next deploy, and an upload there with the path of a seed file is overwritten.

Most records the extensions need come from the extension seed. The container entrypoint writes further records on start, those that cannot be in the extension seed.

# Neighbours

Generated from the relation tables by `check-ontology.py --write-diagrams`. A solid arrow is an asserted relation, a dotted arrow a hypothesis; a slanted box is a file of the repository.

```mermaid
flowchart LR
  c["Seed data"]
  n1[/"data/db.sql.gz"/]
  n2[/"data/fileadmin"/]
  n3["Container entrypoint"]
  n4["Database"]
  n5["Deployment"]
  c -->|"implementedBy"| n1
  c -->|"implementedBy"| n2
  n3 -->|"uses"| c
  n4 -->|"uses"| c
  n5 -->|"uses"| c
  classDef focus fill:#2F99A4,stroke:#15585E,color:#ffffff
  class c focus
```

# Relations

| Relation | Target | Evidence file | Evidence text | Status |
|---|---|---|---|---|
| `implementedBy` | `data/db.sql.gz` | `compose.yml` | `- ./data/db.sql.gz:/seed/db.sql.gz:ro` | asserted |
| `implementedBy` | `data/fileadmin` | `docker/web/Dockerfile` | `COPY data/fileadmin/ /seed/fileadmin/` | asserted |
