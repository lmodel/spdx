---
type: Service
id: https://w3id.org/lmodel/spdx/knowledge/workflows/knowledge-release
genre: reference
title: Knowledge Release (knowledge-release.yaml)
description: "The Knowledge Release workflow, .github/workflows/knowledge-release.yaml: dispatched with a release's tag, or started by a published release once KNOWLEDGE_RELEASE_ENABLED is true, it attaches knowledge-<tag>-<name>.zip, the domain schema as schema-<tag>-<name>.yaml, an evidence table as evidence-<tag>-<name>.tsv, signed build provenance on a public repository, and, once KNOWLEDGE_M365_ENABLED is true, the Microsoft 365 Copilot skills, but only when the bundle or the domain vocabulary changed since the last release that carries one, or when force is set."
resource: .github/workflows/knowledge-release.yaml
relatedTo:
  - https://w3id.org/lmodel/spdx/knowledge/datasets/spdx-linkml-schema
sources:
  - id: knowledge-release.yaml
    resource: .github/workflows/knowledge-release.yaml
    title: the header comment, the on key, the compare and pack steps and the attach job
  - id: notice
    resource: NOTICE
    title: the Knowledge bundle section
  - id: readme.md
    resource: README.md
    title: the Knowledge Trust Ladder (KTL) section
  - resource: CONTRIBUTING.md
    title: the item on the release in Releasing (maintainers)
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:36:44Z"
status: draft
---

# Knowledge Release (knowledge-release.yaml)

`.github/workflows/knowledge-release.yaml` is the workflow named "Knowledge Release". It attaches the knowledge bundle to a GitHub release as a zip file, so that a reader can take the bundle as it stood at that release without cloning the repository.[^knowledge-release.yaml] Beside it go the domain schema, an evidence table of each concept's `generated` record and each `verified` event, signed build provenance on a public repository, and, once the repository variable `KNOWLEDGE_M365_ENABLED` is `true` and `.lokf/m365/` is installed, the Microsoft 365 Copilot skills. It runs no LLM or agent, and it never commits or pushes. NOTICE says that it is a copy of a ktl-sidecar template from the Knowledge Trust Ladder repository.[^notice]

## How it starts

A person, or [Semantic release](semantic-release.md), dispatches it with an existing release's tag and an optional `force` input. A published release starts it too, but only once the repository variable `KNOWLEDGE_RELEASE_ENABLED` is `true`. A header comment says that GitHub starts no workflow for a release created with the default `GITHUB_TOKEN`, so a release job that makes the release that way dispatches this workflow instead.

## Its two jobs

- **`pack`**, named "Validate and pack the bundle (read-only)", runs with `contents: read`. It compares the bundle's git tree at the tag, and the domain vocabulary `.lokf/justfile` names together with the local files it imports, with the same trees at the newest other published release that carries a bundle. When all of them match and `force` is not set, the run ends with a notice and packs nothing. Otherwise it validates the bundle and its relation targets, runs the conventions script, and packs `knowledge-<tag>-<name>.zip`, `schema-<tag>-<name>.yaml` and an evidence table, `evidence-<tag>-<name>.tsv`, one row for each concept's `generated` record and each `verified` event, each with its own `.sha256`. `<name>` is the repository's name unless the repository variable `KNOWLEDGE_RELEASE_NAME` sets another. Once the repository variable `KNOWLEDGE_M365_ENABLED` is `true` and `.lokf/m365/` is installed, it also packs one Copilot skill zip for each instructions file there.
- **`attach`**, named "Attach the zip to the release (privileged)", runs only when `pack` packed something, with `contents: write`, `id-token: write` and `attestations: write`. It runs no third-party packages, checks each file against its checksum, and on a public repository writes each file's signed build provenance as `provenance-<tag>-<name>.intoto.jsonl`, then uploads the files to the release, replacing an earlier upload of the same name.

The README says that a release carries the domain schema copy as `schema-<tag>-spdx.yaml`, on the terms CONTRIBUTING.md gives.[^readme.md] CONTRIBUTING.md says that the workflow attaches the schema copy and the bundle when the bundle changed, and that a release that changes only the schema needs a run with `force`.

[^knowledge-release.yaml]: .github/workflows/knowledge-release.yaml, the header comment, the on key, the compare and pack steps and the attach job
[^notice]: NOTICE, the Knowledge bundle section
[^readme.md]: README.md, the Knowledge Trust Ladder (KTL) section
