# Clarify

## Decisions

- D1 (coordinator, 2026-11-29): `requires-python >=3.11` is accepted as a
  consequence of Pillow 13. State it in the PR description.
- D2 (coordinator, 2026-11-29): follow the repo process with a lean spec and
  three independent evaluator invocations (test, code-quality, product).
- D3: transitive floors (urllib3, certifi, pyasn1, filelock, opentelemetry-api)
  are enforced by the lock, not by new direct dependencies in `pyproject.toml`.
  Only pillow's floor is raised, because pillow is a direct dependency.

## Open Questions

None.
