---
reviewer_role: product-reviewer
reviewer_id: independent-dependency-lock-product-review
---

# PASS

Independent Outer product review of feature 021 (`git diff origin/main...HEAD`,
11 files; `uv.lock` judged via commands, not line by line). No product files were
modified.

## Acceptance Criteria

- **AC1:** `uv.lock` is committed; `uv lock --check` resolves 110 packages with no
  change. `uv sync --locked --extra dev` succeeded locally (uv 0.11.13, Python 3.12.13).
- **AC2:** Floors and audit evidence are recorded in `tasks.md`. Only pillow's direct
  floor moved in `pyproject.toml` (D3), matching "raise floors only where security
  requires it". The audit itself belongs to the test reviewer; I did not rerun it.
- **AC3:** `plan.md` records the Pillow 13 API check and pytest result. Nothing in the
  diff contradicts it.
- **AC4:** `verify.yml` switched to `astral-sh/setup-uv` plus `uv sync --locked --extra dev`.
  README local start uses `uv sync --locked`.

## Developer install path

- After `uv sync --locked --extra dev`, the README fake-embedder command
  (`EMBEDDER=fake python -m uvicorn media_search.main:app`) started with the venv
  interpreter and returned `GET / 200` (temp `MEDIA_SEARCH_DATA`). The semantic path
  (`--extra semantic`, `EMBEDDER=local`) was not run, because it needs the torch and
  OpenCLIP model download. It is covered by the same lock (`uv lock --check`).
- Python >=3.11 is communicated in the README ("uv（Python 3.11以上を使用）"),
  `docs/ARCHITECTURE.md`, `pyproject.toml` and the spec Constraints, and D1 requires
  it in the PR description. Python 3.10 users get a clear resolver error from uv.

## Out of scope

The spec explicitly excludes the Dockerfile and docs other than the README, and
`plan.md` explains the Dockerfile reason (CPU torch from a separate index). These
still use pip, which is acceptable because the lock does not break them: they
resolve from `pyproject.toml` floors. The files that still use pip are
`docs/run-docker.md:35`, `docs/run-ec2.md:32` and `docs/image-auto-tags.md:17`.

## Non-blocking findings

1. README second block ("仮想環境で以下を実行") has no `source .venv/bin/activate`
   (or `uv run`). A reader who skipped the first block gets the system `python`.
   Suggest `uv run python -m uvicorn ...` or one activate line.
2. README "Geminiの有効化" still says `.[gcp]` (pip extras notation). Under uv this
   is `uv sync --locked --extra gcp`. A one-word hint would keep the README
   self-consistent.
3. The PR description should say that the Dockerfile and the docs other than the
   README stay on pip and are not lock-pinned (D1 covers only the Python version).
