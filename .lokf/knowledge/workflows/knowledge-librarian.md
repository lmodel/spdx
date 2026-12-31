---
type: Service
id: https://w3id.org/lmodel/spdx/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, .github/workflows/knowledge-librarian.yaml: a daily schedule and by hand, once KNOWLEDGE_LIBRARIAN_ENABLED is true, it runs an LLM agent with the ktl-librarian skill (pinned through .lokf/pyproject.toml) in a read-only job, applies its patch file on a clean runner, and opens a review pull request with the bundle change from a separate privileged job; a run record is then committed to the knowledge-run-records branch."
resource: .github/workflows/knowledge-librarian.yaml
relatedTo:
  - https://w3id.org/lmodel/spdx/knowledge/policies/ai-covenant
  - https://w3id.org/lmodel/spdx/knowledge/workflows/knowledge-registrar
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key, the six jobs and the setup comment
  - id: notice
    resource: NOTICE
    title: the Knowledge bundle section
  - id: contributing.md
    resource: CONTRIBUTING.md
    title: the item on the ktl pin and sidecar copies moving together
generated:
  by: process:ktl-librarian
  at: "2026-12-28T14:36:44Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian". A header comment says that it runs a scheduled LLM librarian that keeps `.lokf/` in step with the repository, and opens a review pull request with whatever changed.[^knowledge-librarian.yaml] It never pushes to the default branch and never merges. Its schedule fires every day, and a run goes ahead only on one weekday of this repository's own: the day `KNOWLEDGE_LIBRARIAN_DAY` names, or else the one the repository's numeric ID picks, so repositories that share one agent account spread their runs across different days. It is inert until the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`. NOTICE says that it is a copy of a ktl-sidecar template from the Knowledge Trust Ladder repository.[^notice]

## Its six jobs

- **`earlier`** reads what became of the pull requests the workflow opened before, with `pull-requests: read` only and no agent, and decides whether today is this repository's day to run. While one is still open, a scheduled run opens no second one, and it does not propose again what a person declined by closing one without merging.
- **`refresh`** runs the agent under a read-only token with no git credentials on disk, with `contents: read` and `copilot-requests: write`, in the `knowledge-librarian` Environment. It installs the lokf sidecar from the `ktl` pin in `.lokf/pyproject.toml` and installs the ktl-librarian skill fresh from it on every run, skipping that install in the Knowledge Trust Ladder repository itself, where the skill is already source. The wrapper has the agent write its patch file outside the checkout, and a check after the run fails if the checkout itself changed outside `.lokf/knowledge/`, `knowledge_bundle/`, `.lokf/feedback.md`, `.lokf/questions.md` and `.lokf/uv.lock`.
- **`apply`** runs the pen on a clean runner the agent never shared, with a read-only token. It downloads the agent's patch file, applies it with `.lokf/scripts/knowledge-apply.sh`, validates the bundle and runs the conventions script, then packages the bundle's diff for `publish`.
- **`publish`** holds `contents: write` and `pull-requests: write`, runs no agent code, checks that the packaged diff touches only the bundle's own paths and adds no `by: human:` claim, and pushes the branch and opens the pull request when `apply` changed something.
- **`record`** writes this run's record, read-only and with no agent, from the workflow's own context and from what the other jobs reported: the model and harness variables, the work list's digest, the agent's exit status, and each check's outcome.
- **`keep`** commits that record to the `knowledge-run-records` branch, under `.lokf/runs/`, with a token that can write nothing else. A run whose record could not be written fails `record` alone and blocks nothing else.

## Settings it reads

The agent command comes from repository settings. `AGENT_CLI` names it, and `AGENT_API_KEY_ENV` names the variable its credential goes in: `COPILOT_GITHUB_TOKEN` for Copilot CLI, or `ANTHROPIC_API_KEY` for Claude Code. Either `AGENT_USE_JOB_TOKEN` set to `true` or the `AGENT_API_KEY` secret supplies the credential. When `KNOWLEDGE_RETRIEVAL` is `true`, each run that changes the bundle scores whether the index leads the agent to the concept behind each question readers asked, at the cost of one more agent call. A scheduled week with nothing waiting for the librarian runs no agent, except in a month's first seven days.

CONTRIBUTING.md says that the `ktl` pin and the sidecar copies move together, through [Knowledge sync](knowledge-sync.md)'s pull request.[^contributing.md] [Knowledge Registrar](knowledge-registrar.md) gates the pull request this workflow opens, once a person approves scheduled runs on it. [AI covenant](../policies/ai-covenant.md) sets the rules that the agent's changes follow.

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key, the six jobs and the setup comment above the agent step
[^notice]: NOTICE, the Knowledge bundle section
[^contributing.md]: CONTRIBUTING.md, the item on the ktl pin and sidecar copies moving together
