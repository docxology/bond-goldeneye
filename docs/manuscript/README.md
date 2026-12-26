# Manuscript — ARKANGEL (GoldenEye, 1995)

Technical manuscript for the GoldenEye: ARKANGEL BOND film package. The
numbered sections are rendered with token substitution by
`scripts/z_generate_manuscript_variables.py` into `output/manuscript/`.

## Sections

| File | Contents |
|---|---|
| `00_abstract.md` | Abstract |
| `01_introduction.md` | Introduction |
| `02_methodology.md` | Methodology |
| `03_results.md` | Results |
| `04_conclusion.md` | Conclusion |
| `05_experimental_setup.md` | Experimental setup |
| `06_reproducibility.md` | Reproducibility |
| `07_scope_and_related_work.md` | Scope and related work |
| `99_references.md` | References |

## Sidecars

`config.yaml` holds the paper identity and scenario parameters; `SYNTAX.md`
documents token and figure syntax; `references.bib` holds the bibliography for
the EMP and dam-break citations. `config.yaml.example` is a reference copy of
the configurable surface, `layer_contract.yaml` declares the layer contract,
and `preamble.md` carries the LaTeX preamble.

## Generated output and fixture roles

`output/manuscript/` (when present) is the generated render target: the
token-hydrated copies written by `scripts/z_generate_manuscript_variables.py`.
It is git-ignored, regenerable output and never a source copy — edit the
sections here, not there. This repository carries no `_template_resources/` or
other fixture manuscript tree.

## Render

Prerequisites: Python 3.11+ with `uv`; Pandoc 3.x and XeLaTeX for the PDF.

```bash
uv run python scripts/z_generate_manuscript_variables.py
```

Writes `output/data/manuscript_variables.json` and the token-resolved sections
to `output/manuscript/`. Figure links in the sources (`output/figures/...`) are
rewritten to paths relative to the render root (`../figures/...`), so build the
PDF from `output/manuscript/` with Pandoc:

```bash
cd output/manuscript
pandoc [0-9][0-9]_*.md -o ../arkangel.pdf
```

## Repository-standard render path

`docs/manuscript/config.yaml` lists the canonical ordered section `files` for the docxology public-repository standard. Validate and render an offline Markdown/HTML edition with `python scripts/render_manuscript.py --root . --validate-only` and `python scripts/render_manuscript.py --root . --formats md,html`; rendered output and `render_manifest.json` go to `output/manuscript/` and are regenerable.
Sections contain `{{TOKEN}}` markers hydrated by `scripts/z_generate_manuscript_variables.py`; `config.yaml` lists the token-free hydrated sections under `docs/manuscript/resolved/` for the standard renderer. The repository template pipeline remains the source for PDF typesetting.

