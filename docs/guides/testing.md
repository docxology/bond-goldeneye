# Testing — bond-goldeneye

## Main test command

```bash
uv run pytest tests/ --cov=src --cov-fail-under=90
```

`uv run pytest tests/ --cov=src --cov-fail-under=90` runs the full domain, claim-ledger, figure, and manuscript-variable tests; CI also runs ruff, ruff format check, mypy, and the vendor check.

## Additional repository gates

```bash
uv run ruff check src/ scripts/ tests/
```

```bash
uv run mypy src/ scripts/
```

```bash
uv run python scripts/vendor.py --check
```


## Repository-standard test

`tests/test_repository_standard.py` reads real tracked files and verifies the
required standard surfaces, manuscript section contract (no unresolved
placeholders), version consistency across manifests/citation/changelog, and
README/CI/docs presence. Run it with:

```bash
python -m pytest --noconftest tests/test_repository_standard.py -q
```

CI in `.github/workflows/` invokes this test in a `compliance` job alongside
version, manuscript, and API-doc checks.
