# Experimental setup

## Scenario parameters

All parameters are declared in `docs/manuscript/config.yaml` and loaded by
`src/goldeneye/scenario.py::load_scenario_config`. The canonical ARKANGEL
mission uses:

| Parameter | Value |
|---|---|
| Weapon yield | **2000.0** kt |
| Burst altitude | **300.0** km |
| Reservoir volume | **130000000** m^3 |
| Dam head | **75.0** m |
| Facility downstream distance | **8.0** km |
| Access-control layers | **4** |

The orbital-platform geometry (burst nadir at
**60.0**° N, **108.0**° E; target at
**53.5**° N; platform altitude
**300** km; minimum usable elevation
**10**°), the coupling inputs
(**10** m conductor,
**0.10** mm **aluminum**
enclosure, **100** MHz reference frequency,
**50** Ohm load), the canonical
**5**-node regional grid, and the
**3** downstream stations are declared in
`docs/manuscript/config.yaml` (the `orbit` and `coupling` blocks) and
`src/goldeneye/scenario.py` (the grid and stations).

The EMP envelope constants are fixed in `src/goldeneye/emp_model.py`: an
amplitude anchor of **50000** V/m at the
**1000** kt reference yield and an empirical yield
exponent of **0.85**. The same module also records a
**0.3**\% prompt-gamma fraction, but no function reads
it — the envelope has no Compton source term, so that value is provenance for
the amplitude anchor rather than a parameter of the calculation
(`tests/test_emp_model.py::TestGammaFractionIsReportedNotConsumed` holds this
to be true). (The **90125** V/m nadir
field reported in the results is *computed* from those constants at the
scenario yield, not itself a constant.) The **4**
vulnerability-class thresholds are fixed in `src/goldeneye/kill_radius.py`,
and the **50000** V/m military withstand level used for
the protection margin is declared in `src/goldeneye/scenario.py`.

## Software environment

The package is tested under Python **3.15.2** with NumPy
**2.4.2** and matplotlib; bond-api and bond-utilities are installed as
local path dependencies. This environment snapshot belongs to manuscript
revision **2026-08-04**, the date declared in
`docs/manuscript/config.yaml`. No token reads the wall clock at generation time, so
regenerating the manuscript in this environment rewrites the same bytes (see
§Reproducibility).

## Verification gates

The enforced gates are `uv run pytest tests/ --cov=src --cov-fail-under=90`
(line and branch), `uv run ruff check` and `uv run ruff format`, `uv run mypy
src/ scripts/`, a zero-mock audit of `tests/`, and a live cross-reference test
that every manuscript token (the double-brace variables in the numbered
sections) is produced by `generate_variables()`.
