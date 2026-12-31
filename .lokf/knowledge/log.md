# Change Log

## 2026-12-28

* **Changed**: Generated artefacts now lists `project/linkml/` and `project/rdf/`, which `just gen-merged-schema` and `just gen-rdf` write; `project.justfile` added both recipes on 2026-11-07, after this concept was derived.
* **Changed**: Scope, influences and mappings no longer claims an influence from lmodel/slsa; README.md's Influences section, which stated it, is gone.
* **Open question**: Scope, influences and mappings: README.md's Influences section, which said the schema's release asset and governance files follow lmodel/slsa, has been removed. Whether that still holds, and where it is now stated if so, cannot be settled from the repository as it stands.
* **Changed**: LinkML now records 1.12.2, the version `uv.lock` pins since the 2026-12-22 dependency bump, and the body's existing link to Generated artefacts is now a typed `references` relation.
* **Changed**: Security policy's surface list now names `scorecard.yml` and `codeql.yml`, which SECURITY.md already listed; neither workflow has a concept of its own yet.
* **Changed**: the source map now names `.release/`, added 2026-11-15 and tracked by Dependabot, which fed no concept until Semantic release's sources picked it up this run.
* **Changed**: Semantic release now names `.release/package.json` and `.release/package-lock.json` as the source of the pinned tools `npm ci --prefix .release` installs; neither path had a concept or a source entry.
* **Changed**: Knowledge Librarian now describes six jobs (earlier, refresh, apply, publish, record, keep), the daily schedule gated to one weekday, and the `.lokf/pyproject.toml` skill pin that replaced `TRUST_LADDER_SKILLS_REF`; the sidecar moved from v0.59.0 to v0.80.0 across seven syncs since this concept was derived.
* **Changed**: Knowledge sync now describes four jobs (earlier, sync, lock, publish), the daily schedule the workflow actually runs on, and the `.lokf/pyproject.toml` pin it moves; the old `review` and `push-workflows` jobs and the `TRUST_LADDER_SKILLS_REF` pin no longer exist.
* **Open question**: Knowledge sync (knowledge-sync.yaml): CONTRIBUTING.md's item on the ktl pin still calls this workflow's pull request weekly. The workflow's own schedule is a daily cron (`10 4 * * *`) with no weekly gate, so that word in CONTRIBUTING.md may need updating.
* **Changed**: Knowledge Registrar's scheduled run is 06:17 UTC, the cron line's own time, not 06:00.
* **Changed**: Knowledge Release now packs an evidence table and signed build provenance beside the zip, compares the domain vocabulary as well as the bundle, and gates the Copilot skills on KNOWLEDGE_M365_ENABLED, none of which this concept named.
* **Changed**: Lint & docs' existing links to Build and test and to Knowledge Registrar are now typed `references` relations; no relation had joined this concept to the graph.

## 2026-11-15

* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The Knowledge website workflow concept describes the Hugo build that replaced the Astro one.
* **Changed**: The documentation site, the knowledge sources and the licence policy describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `spdx.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-10-29

* **Changed**: the generators' settings moved from `config.yaml` to `.linkml/generators.yaml`.
* **Added**: Build and test (main.yaml), from `.github/workflows/main.yaml`.
* **Added**: Lint & docs (lint-and-docs.yaml), from `.github/workflows/lint-and-docs.yaml`.
* **Added**: Semantic release (semantic-release.yml), from `.github/workflows/semantic-release.yml`.
* **Added**: Upstream watch (upstream-watch.yaml), from `.github/workflows/upstream-watch.yaml`.
* **Added**: Knowledge website (knowledge-website.yaml), from `.github/workflows/knowledge-website.yaml`.
* **Added**: Knowledge Registrar (knowledge-registrar.yaml), from `.github/workflows/knowledge-registrar.yaml`.
* **Added**: Knowledge Librarian (knowledge-librarian.yaml), from `.github/workflows/knowledge-librarian.yaml`.
* **Added**: Knowledge Release (knowledge-release.yaml), from `.github/workflows/knowledge-release.yaml`.
* **Added**: Knowledge sync (knowledge-sync.yaml), from `.github/workflows/knowledge-sync.yaml`.
* **Added**: Security policy, from `SECURITY.md`.
* **Added**: AI covenant, from `AI_COVENANT.md`.
* **Added**: License and attribution, from `NOTICE`.
* **Added**: spdx documentation site, from `website/` and the README.
* **Removal**: the sidecar's two example services, which the real concepts replace.
* **Added**: spdx LinkML schema, from `src/spdx_linkml/schema/` and `scripts/spdx_to_linkml.py`.
* **Added**: SPDX model copy, from `src/spdx_linkml/schema/upstream/spdx-model.ttl` and NOTICE.
* **Added**: Generated artefacts, from the justfile, `config.yaml` and `config.public.mk`.
* **Added**: Test data and schema tests, from `tests/`.
* **Added**: SPDX examples copy, from `tests/data/spdx-examples/`.
* **Added**: SPDX specification 3.0.1, from docs/about.md, the README and the schema header.
* **Added**: LinkML, from the repository's own files.
* **Added**: Element names and the shared namespace, from the converter, `.linkmllint.yaml` and the README.
* **Added**: Scope, influences and mappings, from the README and docs/about.md.
* **Added**: Regenerate and test the schema, from CONTRIBUTING.md and the justfiles.
* **Added**: Release the schema, from CONTRIBUTING.md, CHANGELOG.md and `.releaserc.json`.
* **Added**: Move to a new SPDX release, from docs/about.md and the converter.
* **Added**: Validate data against the schema, from docs/about.md and tests/data/README.md.
* **Source map**: the map names every repository path the bundle derives from, the concepts each yields and how to re-check it, and the paths left out with the reason for each.
* **Initialization**: Scaffolded the LOKF bundle for spdx with placeholder
  services. Real concepts to follow.
