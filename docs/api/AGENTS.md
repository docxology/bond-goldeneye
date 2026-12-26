# API reference directory — bond-goldeneye

## Purpose

`docs/api/` is the standard API documentation surface for the `goldeneye`
BOND film package. It indexes the generated Python API and links the mission
and physics architecture guides.

## Key Files

- `README.md` — API overview and generator instructions.
- `index.md` — generated AST index of `src/goldeneye/` modules and symbols.
- `../architecture.md` — layer topology and pure-core module table.
- `../testing_philosophy.md` — test and verification conventions.

## Dependencies

- `scripts/build_api_docs.py` — generates and verifies `index.md`.
- `src/goldeneye/` — package source inspected by the generator.

## Development Guidelines

- Never hand-edit `index.md`; run `python scripts/build_api_docs.py --write`.
- Verify freshness with `python scripts/build_api_docs.py --check`.
- Keep links to architecture and testing guides valid.
- Do not include secrets or machine-local paths in API documentation.
