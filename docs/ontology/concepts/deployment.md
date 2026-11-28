---
type: Instance Component
title: "Deployment"
description: "The GitOps path: a merge to main builds the image, and the workflow Deploy (Update) rolls it out on the host."
status: draft
timestamp: 2026-11-28
---

# Definition

Deployment is GitOps-driven: a merge to `main` builds and pushes the container image, and the workflow "Deploy (Update)" runs after a successful build and updates the host with `make update`. Nobody edits the server by hand. Besides the containers, `make update` applies the extension seed, installs the nr-llm use-case packs, runs the upgrade wizards of nr-ai-search and removes the schema leftovers with a command of the site package.

The workflow "Deploy (Fresh Install)", started by hand, first runs `make reset`, which deletes the volumes of the database, fileadmin, `var` and `config` (so the next start generates `settings.php` again and applies the extension seed), so the stack starts again from the seed data; then it runs `make update` like every deploy.

# Neighbours

Generated from the relation tables by `check-ontology.py --write-diagrams`. A solid arrow is an asserted relation, a dotted arrow a hypothesis; a slanted box is a file of the repository.

```mermaid
flowchart LR
  c["Deployment"]
  n1["Container image"]
  n2["TYPO3 demo instance"]
  n3["Extension seed"]
  n4["netresearch/nr-ai-search"]
  n5["netresearch/nr-llm"]
  n6["Seed data"]
  n7["Site package"]
  c -->|"uses"| n1
  c -->|"uses"| n2
  c -->|"uses"| n3
  c -->|"uses"| n4
  c -->|"uses"| n5
  c -->|"uses"| n6
  c -->|"uses"| n7
  classDef focus fill:#2F99A4,stroke:#15585E,color:#ffffff
  class c focus
```

# Relations

| Relation | Target | Evidence file | Evidence text | Status |
|---|---|---|---|---|
| `uses` | [Container image](container-image.md) | `.github/workflows/update.yml` | `workflows: ["Build"]` | asserted |
| `uses` | [Extension seed](extension-seed.md) | `.github/workflows/update.yml` | `docker compose version make update` | asserted |
| `uses` | [TYPO3 demo instance](demo-instance.md) | `.github/workflows/update.yml` | `cd /opt/typo3-demo` | asserted |
| `uses` | [Seed data](seed-data.md) | `.github/workflows/install.yml` | `make reset make up` | asserted |
| `uses` | [Site package](site-package.md) | `Makefile` | `@rc=0; $(TYPO3) demo:schema:remove-leftovers` | asserted |
| `uses` | [netresearch/nr-llm](extensions/nr-llm.md) | `Makefile` | `$(MAKE) install-usecase-packs` | asserted |
| `uses` | [netresearch/nr-ai-search](extensions/nr-ai-search.md) | `Makefile` | `vendor/bin/typo3 upgrade:run nrAiSearch_rebuildIndexForSourceState` | asserted |
