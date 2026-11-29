# Tasks

- [x] T010 Generate `uv.lock`; raise the pillow floor and requires-python (AC1, AC2).
- [x] T020 pip-audit the locked set; check Pillow 13 removals; run pytest (AC2, AC3).
- [x] T030 Switch CI and the README to `uv sync --locked` (AC4).
- [x] T040 Independent lean test/code-quality/product reviews, hooks, CI.

## Observed evidence

- `uv lock`: 110 packages; pillow 13.0.0, urllib3 2.8.0, certifi 2026.11.20,
  pyasn1 0.6.5, filelock 4.3.2, opentelemetry-api 1.45.2.
- `uvx pip-audit -r <export> --no-deps --disable-pip`: No known vulnerabilities found.
- pytest on the locked set (dev extra, Python 3.12.13): 194 passed, 1 skipped.
- Independent lean test, code-quality and product reviews: PASS
  (harness/reviews/021-dependency-lock/). Applied the product review's README
  notes after review: fake-embedder command uses `uv run`; the gcp extra is
  shown as `uv sync --locked --extra gcp`.
