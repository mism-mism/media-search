# Plan

- `uv lock` with `pillow>=13.0.0` and `requires-python >=3.11`; nothing else
  in `pyproject.toml` changes.
- Verify: `uv export --all-extras --no-emit-project` → `uvx pip-audit
  --no-deps --disable-pip`; `uv sync --extra dev` → pytest.
- Pillow 13 review: the release notes list no removals in the APIs used here
  (`Image.new/open/save/convert/thumbnail/resize/copy/putpixel`, `.size/.format`, `ImageOps.exif_transpose/crop`,
  `ImageEnhance`). `thumbnail()` on RGBA images now applies `reducing_gap`,
  which can change output pixels slightly; no test depends on exact pixels.
- CI: replace `setup-python` plus pip with `astral-sh/setup-uv` and
  `uv sync --locked --extra dev`. `scripts/verify` already prefers `.venv/bin/python`.
- README: install with `uv sync --locked`.
- Dockerfile left on pip: it installs CPU-only torch from the PyTorch index,
  which the lock does not model. Converting it is a separate change.
