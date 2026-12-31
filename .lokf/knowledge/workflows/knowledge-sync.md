---
type: Service
id: https://w3id.org/lmodel/spdx/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, .github/workflows/knowledge-sync.yaml: every day at 04:10 UTC and by hand, it moves the sidecar's copies and the ktl pin in .lokf/pyproject.toml to the newest Knowledge Trust Ladder release through one pull request from the knowledge-sync branch, opened with the KNOWLEDGE_SYNC_TOKEN secret, and holds the workflow changes for a person to apply."
resource: .github/workflows/knowledge-sync.yaml
relatedTo:
  - https://w3id.org/lmodel/spdx/knowledge/workflows/knowledge-librarian
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the four jobs
  - id: notice
    resource: NOTICE
    title: the Knowledge bundle section
  - id: contributing.md
    resource: CONTRIBUTING.md
    title: the item on the ktl pin and sidecar copies moving together
  - resource: .github/PULL_REQUEST_TEMPLATE/knowledge-sync.md
    title: the sync pull request's template
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:36:44Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync". A header comment says that it keeps the sidecar's copies and the `ktl` pin in `.lokf/pyproject.toml` at the newest release of Knowledge Trust Ladder, the repository that publishes the skills.[^knowledge-sync.yaml] NOTICE says that it is a copy of a ktl-sidecar template from that repository.[^notice] It runs by hand and every day at 04:10 UTC, reading the pin out of `.lokf/pyproject.toml` rather than out of `knowledge-librarian.yaml`. It runs no LLM or agent and no code from the release, and it never pushes to the default branch or merges.

## Its jobs

- **`earlier`** reads the pin, the newest Knowledge Trust Ladder release, and the state of the workflow's branch and last pull request, with `contents: read` and `pull-requests: read`. It is skipped in the Knowledge Trust Ladder repository itself.
- **`sync`** runs when the pin is behind, under a read-only token. It runs this repository's own `.lokf/scripts/knowledge-sync.sh --workflow sync`, which moves the pin, relocks, reads the release's manifest and templates from the locked package as data, copies them over the repository's copies and writes the changelog entry, then hands the change on as a patch artifact with its SHA-256.
- **`lock`** runs only when `sync` changed something, under a read-only token, and has the default branch's copy of the script check that patch and resolve its lock again from the index. Nothing this job writes is kept; `publish` takes its word alone.
- **`publish`** takes the patch `sync` wrote, by its SHA-256, checks it again with the default branch's copy of the script, and opens or refreshes one pull request from the `knowledge-sync` branch. It runs in the `knowledge-sync` Environment and pushes with the `KNOWLEDGE_SYNC_TOKEN` secret, because the pin is under `.lokf/pyproject.toml` and the workflow changes a release brings are under `.github/workflows/`, which the job's own token may not push. Without the secret it attaches the patches to the run and opens nothing.

The workflow changes a release brings are held, not pushed: `publish` attaches them as `knowledge-sync-workflows`, and a person who has read them applies them.

CONTRIBUTING.md says that the `ktl` pin and the sidecar copies move together, through this workflow's pull request.[^contributing.md] [Knowledge Librarian](knowledge-librarian.md) reads the pin this workflow moves.

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the four jobs
[^notice]: NOTICE, the Knowledge bundle section
[^contributing.md]: CONTRIBUTING.md, the item on the ktl pin and sidecar copies moving together

## Open questions

- 2026-12-28, process:ktl-librarian: CONTRIBUTING.md's item on the ktl pin still calls this workflow's pull request weekly. The workflow's own schedule is a daily cron (`10 4 * * *`) with no weekly gate, so that word in CONTRIBUTING.md may need updating.
