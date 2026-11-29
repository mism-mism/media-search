---
id: "021"
status: active
profile: lean
profile_reason: "Dependency pinning and security upgrades; no API, domain, auth or storage changes"
---

# Spec: dependency-lock

## Problem

`pyproject.toml` declares only `>=` floors and the repository has no lockfile,
so installed versions are neither reproducible nor auditable. The versions a
fresh install resolved included packages with known vulnerabilities (pillow
12.3 had 42 advisories; urllib3, certifi, pyasn1, filelock, opentelemetry-api).

## Goal

A committed `uv.lock` pins the full dependency set (base plus the `dev`, `gcp`,
`gemini-key` and `semantic` extras) at versions with no known vulnerabilities,
and CI installs from it.

## User

Maintainers and CI.

## Requirements

- Lock every extra listed above in one `uv.lock`.
- Raise `pyproject.toml` floors only where security requires it.
- Touch no dependency outside this security group.

## Acceptance Criteria

- AC1. `uv.lock` exists, covers base + dev/gcp/gemini-key/semantic, and
  `uv lock --check` passes against `pyproject.toml`.
- AC2. The locked set contains pillow >=13.0.0, urllib3 >=2.8.0,
  certifi >=2026.10.18, pyasn1 >=0.6.5, a fixed filelock, and
  opentelemetry-api >=1.45.2. `uvx pip-audit` over the exported locked set
  reports zero known vulnerabilities.
- AC3. The Pillow 13 removals were checked against the Pillow APIs used in
  `src/` and `tests/`. The full pytest suite passes on the locked set.
- AC4. CI (`verify.yml`) and the README install steps use the lock
  (`uv sync --locked`).

## Out of Scope

Other dependency upgrades. Converting the Dockerfile and docs other than the
README to uv (the Dockerfile installs CPU torch from a separate index; see
plan.md).

## Constraints

Pillow 13 drops Python 3.10, so `requires-python` becomes `>=3.11`
(Python 3.10 reached end of life in October 2026).

## Open Questions

None.
