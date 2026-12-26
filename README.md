# GoldenEye: ARKANGEL — Special-Agent Mission Software

For the distribution version, checkout Python selection, dependency sources,
and citation records, see [package maintenance](docs/package-maintenance.md).

A BOND-suite film package for *GoldenEye* (1995), mission codename **ARKANGEL**.
It models, as deterministic closed-form physics, the coupled threat surfaces
of the film:

1. **Orbital EMP weapon & platform** — a high-altitude nuclear-burst model from
   detonation geometry to ground-level E1 field and the E1/E2/E3 pulse
   (`emp_model.py`), plus the Keplerian orbital platform delivering it
   (`orbital_mechanics.py`).
2. **Electronics kill radius** — per vulnerability class (unprotected,
   commercial, MIL-STD-188-125 hardened, legacy vacuum-tube) via deterministic
   bisection (`kill_radius.py`).
3. **EM coupling & shielding** — skin depth, Schelkunoff shielding
   effectiveness, conductor coupling and protection margin over sensitive
   infrastructure (`coupling.py`).
4. **Regional power-network resilience** — per-asset survival from the field
   envelope, most-reliable and edge-disjoint source-to-load routing
   (`grid_resilience.py`).
5. **Arkangel dam security** — layered defense-in-depth access control and
   breach-flood risk (`dam_security.py`), extended by a volume-conserving
   breach hydrograph and downstream station table (`breach_hydrograph.py`).

The seven concept modules are pure and infrastructure-free: they can be
imported in any Python environment with no BOND layer. A thin adapter
(`src/goldeneye/mission.py`) implements the frozen `bond_api.MissionProvider`
protocol (brief / recon / plan / execute / debrief) and registers the mission's
analytical gadgets with the `bond_api.GadgetRegistry`, so the suite's
orchestrator discovers it by slug.

## Mission model

```mermaid
flowchart TD
    accTitle: GoldenEye implemented mission analyses
    accDescr: Orbital EMP burst geometry, vulnerability thresholds, regional power graph and Arkangel dam layers feed Keplerian platform delivery, E1/E2/E3 burst field and bisection electronics kill radii; Schelkunoff EM shielding margin and post-burst edge-disjoint power-grid resilience; Defense-in-depth dam access risk and volume-conserving downstream breach hydrograph. The mission adapter returns EMP footprint, shielding margins, surviving grid paths and flood wave with provenance, then a debrief.
    I["Orbital EMP burst geometry, vulnerability thresholds, regional power graph and Arkangel dam layers"]
    G0["Keplerian platform delivery, E1/E2/E3 burst field and bisection electronics kill radii"]
    I --> G0
    G1["Schelkunoff EM shielding margin and post-burst edge-disjoint power-grid resilience"]
    I --> G1
    G2["Defense-in-depth dam access risk and volume-conserving downstream breach hydrograph"]
    I --> G2
    O["mission.py: execute returns MissionOutcome<br/>EMP footprint, shielding margins, surviving grid paths, flood wave and provenance"]
    G0 --> O
    G1 --> O
    G2 --> O
    O --> F["debrief: mission summary"]
```

The branches group implemented capabilities; they do not imply a runtime order.

**Source map:** [`orbital_mechanics.py`](src/goldeneye/orbital_mechanics.py), [`emp_model.py`](src/goldeneye/emp_model.py), [`kill_radius.py`](src/goldeneye/kill_radius.py); [`coupling.py`](src/goldeneye/coupling.py), [`grid_resilience.py`](src/goldeneye/grid_resilience.py); [`dam_security.py`](src/goldeneye/dam_security.py), [`breach_hydrograph.py`](src/goldeneye/breach_hydrograph.py), [`scenario.py`](src/goldeneye/scenario.py); [`mission.py`](src/goldeneye/mission.py).

## Quick start

```bash
uv sync --extra dev
uv run pytest tests/ --cov=src --cov-fail-under=90

# Mission phases (thin CLIs)
uv run python scripts/brief.py
uv run python scripts/recon.py "assess the Arkangel facility"
uv run python scripts/plan.py
uv run python scripts/execute.py      # runs the analysis, persists outcome + provenance
uv run python scripts/debrief.py       # reads the persisted outcome, prints lessons

# Manuscript variables + figures + resolved tree
uv run python scripts/z_generate_manuscript_variables.py
```

`uv sync` resolves `bond-api` and `bond-utilities` from `vendor/` via
`[tool.uv.sources]` — neither is on PyPI, and both are carried in this tree, so a
clone needs no sibling checkout. `STANDALONE.md` records the bare-clone path and
the fallback when `uv` is unavailable.

Regenerable artifacts land under `output/` (git-ignored): the mission outcome
(`data/arkangel_outcome.json` in bond-api wire format), the provenance record
(`data/arkangel_mission.json` via `bond_utilities.mission_io`), the
manuscript-variable map, and three concept figures
(`figures/emp_footprint.png`, `figures/flood_wave.png`,
`figures/grid_resilience.png`).

## Canonical ARKANGEL scenario

| Parameter | Value |
|---|---|
| Weapon yield | 2000 kt |
| Burst / orbit altitude | 300 km |
| Reservoir volume / head | 1.3e8 m³ / 75 m |
| Facility downstream | 8 km |
| Access-control layers | 4 |
| Regional grid nodes / lines | 5 / 6 |
| Downstream inundation stations | 3 |

Scenario defaults live in `docs/manuscript/config.yaml` and
`src/goldeneye/scenario.py::ARKANGEL`; every manuscript token derives from them.

## Modules

Every module under `src/goldeneye/` and what it computes:

| Module | One-line description |
| --- | --- |
| `emp_model.py` | Burst-to-ground E1 field envelope, geometry and horizon, yield scaling, atmospheric attenuation, and the normalized E1/E2/E3 double-exponential waveform. |
| `orbital_mechanics.py` | Circular-orbit period and speed (vis-viva), great-circle central angle, platform elevation, slant range, visibility, and overhead pass duration. |
| `kill_radius.py` | Four electronics vulnerability classes, per-class kill radius by deterministic bisection, kill area, footprint fraction, and a smooth damage-probability logistic. |
| `coupling.py` | Skin depth, Schelkunoff absorption + reflection shielding effectiveness, conductor effective height, induced voltage, conducted current, and protection margin. |
| `grid_resilience.py` | Per-asset survival from the local field, most-reliable source-to-load path (Dijkstra on `−log` survival), edge-disjoint path count (Edmonds-Karp), and the network resilience report. |
| `dam_security.py` | Defense-in-depth access-control cascade (cumulative detection, expected response time, security score) and breach-flood risk (Froehlich 1995 peak outflow, Ritter 1892 dam break). |
| `breach_hydrograph.py` | Froehlich (2008) breach width, volume-conserving triangular outflow hydrograph, and the downstream station inundation table. |
| `scenario.py` | Composition layer: the canonical `ARKANGEL` scenario, `docs/manuscript/config.yaml` overlay, the deterministic `analyze_arkangel()` result, and the canonical input hash. |
| `manuscript_variables.py` | Hydrates every manuscript `{{TOKEN}}` from config + analysis, and resolves the section tree into `output/manuscript/`. |
| `mission.py` | The only `bond_api` importer: the frozen `MissionProvider` adapter plus the `GADGETS` registry. |
| `figures/emp_footprint.py` | Renders the EMP threat envelope and per-class kill radii. |
| `figures/flood_wave.py` | Renders the Ritter dam-break flood wave. |
| `figures/grid_resilience.py` | Renders the regional grid with per-asset survival. |

## MissionProvider surface (frozen)

`src/goldeneye/mission.py` exposes the BOND protocol contract that the CLI,
coordinator and orchestrator consume. Its public shape is stable and must not
change:

| Member | Signature | Returns |
| --- | --- | --- |
| `MissionProvider.film` | attribute | `"goldeneye"` (the discovery slug) |
| `brief` | `() -> MissionBrief` | 5 objectives, 2 assets, 3 constraints |
| `recon` | `(ReconRequest) -> ReconReport` | 5 findings |
| `plan` | `(MissionBrief) -> MissionPlan` | 9 ordered steps |
| `execute` | `(MissionPlan) -> MissionOutcome` | full analysis + `Provenance` (seed 0, input hash) |
| `debrief` | `(MissionOutcome) -> Debrief` | 6 lessons |
| `GADGETS` | module-level `GadgetRegistry` | 20 callables registered under `goldeneye` |

Discovery: `bond_api.discovery.load_provider("goldeneye")`.

## Layout

```
src/goldeneye/        pure core (7 concept modules) + scenario composition,
                      manuscript_variables, figures/, mission.py (protocol adapter)
scripts/              thin orchestrators (brief/recon/plan/execute/debrief/z_generate)
tests/                zero-mock suite; 90% line+branch floor enforced on src/
docs/manuscript/      ARKANGEL sections + config.yaml + references.bib
docs/                 agent rulebook (read-first protocol, architecture, testing)
```

Verification gates — all four must pass before any change is done:

```bash
uv run pytest tests/ --cov=src --cov-fail-under=90
uv run ruff check src/ scripts/ tests/
uv run ruff format --check src/ scripts/ tests/
uv run mypy src/ scripts/
uv run python scripts/vendor.py --check
```

CI runs these gates on every push and pull request
(`.github/workflows/verify.yml`).

Measured test count and coverage live in `docs/_generated/COUNTS.md` (generated
from a real run) and are deliberately not quoted in this file, so it cannot go
stale.

See `AGENTS.md` for the layer contract, [`docs/README.md`](docs/README.md) for
the documentation index, `docs/architecture.md` for the module-by-module
architecture, and `docs/agent_instructions.md` for the read-first behavioral
rules. The canonical remote is
`github.com/docxology/bond-goldeneye`; `STANDALONE.md` records how to install
and verify this tree outside the suite working tree.

## License and citation

This package is released under the MIT license (see [LICENSE](LICENSE)); cite it using [CITATION.cff](CITATION.cff). Documentation lives under [docs/](docs/README.md), including the [documentation index](docs/documentation-index.md), [verification notes](docs/verification.md), and [API reference](docs/api/README.md).
