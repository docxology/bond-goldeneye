# Getting started — bond-goldeneye

Python >= 3.11 and uv; run `uv sync --extra dev` to install the locked development environment (vendored `bond-api` and `bond-utilities` resolve locally). Online verification (`verify.yml`) also validates the manuscript variables with `scripts/z_generate_manuscript_variables.py`.

## Repository layout

- `docs/` — documentation, guides, manuscript, API notes, release notes
- `tests/` — test suite
- `.github/workflows/` — continuous integration
- stack manifest: `pyproject.toml`

## First checks

```bash
uv run pytest tests/ --cov=src --cov-fail-under=90
python scripts/check_versioning.py --root .
python scripts/render_manuscript.py --root . --validate-only
```

See [../verification.md](../verification.md) for what each command proves and
[../repository-standard.md](../repository-standard.md) for the standard.
