---
reviewer_role: test-reviewer
reviewer_id: independent-dependency-lock-test-review
---

# PASS

Reviewed `git diff origin/main...HEAD` (branch `chore/uv-lock-security`) against
spec AC1–AC4, clarify D1–D3 and `rules/testing.md`. Separate evaluator
invocation; no code, tests, specs or lock were modified.

- AC1: `uv lock --check` → exit 0 ("Resolved 110 packages"). `uv.lock` has
  `requires-python = ">=3.11"` and
  `provides-extras = ["dev", "gcp", "gemini-key", "semantic"]`.
- AC2: `uv export --all-extras --no-emit-project --no-hashes` (351 lines) pins
  pillow 13.0.0, urllib3 2.8.0, certifi 2026.11.20, pyasn1 0.6.5,
  filelock 4.3.2, opentelemetry-api 1.45.2, all at or above the floors.
  `uvx pip-audit -r req.txt --no-deps --disable-pip` → "No known
  vulnerabilities found" (only the standard warning about unhashed pins).
- AC3: `uv sync --locked --extra dev` then `.venv/bin/python -m pytest -q` on
  Pillow 13.0.0 / Python 3.12.13 → **194 passed, 1 skipped**, 1 unrelated
  Starlette testclient deprecation warning. Pillow usage in `src/` and `tests/`:
  `Image.new/open`, `.save/.convert/.copy/.thumbnail/.putpixel/.resize`,
  `.format/.size`, `ImageOps.exif_transpose/crop`, `ImageEnhance.Brightness/Color`.
  None of these are removed in Pillow 13, so the plan.md compatibility claim
  holds. The plan's list leaves out `.resize` (`eval/sku_corpus.py`) and
  `.format/.size` (tests), but those are core APIs and the suite runs them on 13.0.0.
  The `thumbnail()` `reducing_gap` change matters only for RGBA input
  (`gemini_annotator.py` calls thumbnail before convert). No test asserts
  exact pixels. `test_cli_020` checks only format and maximum size.
- AC4: `verify.yml` uses `astral-sh/setup-uv@v6` (python 3.12) +
  `uv sync --locked --extra dev`. `scripts/verify` prefers `.venv/bin/python`
  (line 177). README local steps use `uv sync --locked`.
- `FEATURE=021-dependency-lock ./scripts/verify`: 12 passed. The only failures
  were the evaluator review files, which were missing before this review.

Gaps (non-blocking, lean profile): no automated test guards against a stale
lock or a vulnerable lock. CI `--locked` covers staleness. pip-audit is not part
of CI, so AC2 holds as of today's run only.
