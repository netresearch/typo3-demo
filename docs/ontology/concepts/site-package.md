---
type: Instance Component
title: "Site package"
description: "packages/netresearch-demo-site and packages/falkenquell-site with the site configurations in config/sites: templates, site sets and commands of the two sites."
status: draft
timestamp: 2026-11-28
---

# Definition

The site packages are the TYPO3 extensions `netresearch/typo3-demo-site` in `packages/netresearch-demo-site` and `netresearch/falkenquell-site` in `packages/falkenquell-site`. `composer.json` installs them from a path repository, so they are part of the image. They hold the templates, the site sets and the commands of the instance, among them `demo:schema:remove-leftovers`, which every deploy runs. The site configurations in `config/sites/default` and `config/sites/falkenquell` load the site sets of the two packages.

# Neighbours

Generated from the relation tables by `check-ontology.py --write-diagrams`. A solid arrow is an asserted relation, a dotted arrow a hypothesis; a slanted box is a file of the repository.

```mermaid
flowchart LR
  c["Site package"]
  n1[/"config/sites/default/config.yaml"/]
  n2[/"config/sites/falkenquell/config.yaml"/]
  n3[/"packages/falkenquell-site"/]
  n4[/"packages/netresearch-demo-site"/]
  n5["Container image"]
  n6["netresearch/nr-browser-ai"]
  n7["Deployment"]
  c -->|"implementedBy"| n1
  c -->|"implementedBy"| n2
  c -->|"implementedBy"| n3
  c -->|"implementedBy"| n4
  c -->|"partOf"| n5
  c -->|"uses"| n6
  n7 -->|"uses"| c
  classDef focus fill:#2F99A4,stroke:#15585E,color:#ffffff
  class c focus
```

# Relations

| Relation | Target | Evidence file | Evidence text | Status |
|---|---|---|---|---|
| `implementedBy` | `packages/netresearch-demo-site` | `packages/netresearch-demo-site/composer.json` | `"name": "netresearch/typo3-demo-site",` | asserted |
| `implementedBy` | `packages/falkenquell-site` | `packages/falkenquell-site/composer.json` | `"name": "netresearch/falkenquell-site",` | asserted |
| `implementedBy` | `config/sites/default/config.yaml` | `config/sites/default/config.yaml` | `- netresearch/demo-site` | asserted |
| `implementedBy` | `config/sites/falkenquell/config.yaml` | `config/sites/falkenquell/config.yaml` | `- netresearch/falkenquell` | asserted |
| `partOf` | [Container image](container-image.md) | `docker/web/Dockerfile` | `COPY config/ config/ COPY packages/ packages/` | asserted |
| `uses` | [netresearch/nr-browser-ai](extensions/nr-browser-ai.md) | `packages/netresearch-demo-site/Configuration/Sets/NetresearchDemo/config.yaml` | `- netresearch/browser-ai` | asserted |

# Notes

- The `partOf` row cites the copy of `packages/` in the runtime stage of `docker/web/Dockerfile`, which brings both site packages into the image. `COPY packages/ packages/` alone occurs twice, once in the builder stage and once in the runtime stage, so the evidence includes the line before it.
- `uses` nr-browser-ai: the site set `netresearch/demo-site` depends on the set `netresearch/browser-ai`, which brings the rendering of the browser assistant. The other extensions the site set depends on are not modelled here.
