# Results

Run via the ARKANGEL mission software against the canonical scenario
(`scripts/execute.py`), all figures and values below are the deterministic
output of the pure domain core.

## EMP threat envelope

For the canonical weapon (**2000.0** kt at **300.0** km),
the E1 peak field directly under the burst is **90125** V/m,
carrying a peak electromagnetic energy density ($0.5\cdot\varepsilon_0\cdot E^2$) of
**0.036** J/m$^3$ at the moment of peak. The
illuminated footprint is bounded by the geometric horizon at
**1978** km radius, an area of **12291795** km^2.
Because the prompt-flux absorption is negligible along the vacuum path at this
altitude, the field decays with the squared geometric projection $\sin^2\psi$
across the footprint.

![EMP threat envelope and kill radii](../../figures/emp_footprint.png){#fig:emp_footprint width=100%}

## Kill radius by vulnerability class

Across the **4** vulnerability classes
(**unprotected, commercial, military, legacy_tube**), kill radii span the full spectrum of the footprint:

| Class | Kill radius (km) |
|---|---|
| Unprotected microelectronics | **1978.0** |
| Commercial / semi-hardened | **849.2** |
| MIL-STD-188-125 hardened | **268.7** |
| Legacy vacuum-tube / relay | **0.0** |

Unprotected microelectronics are destroyed over essentially the entire visible
footprint (**100.0**\% of it); hardened facilities retain a
modest survival zone; legacy vacuum-tube electronics, with their
**0.0** km radius, are immune at every realistic range in
this scenario — a direct consequence of their orders-of-magnitude higher
threshold. The figure above shows how these radii trade off against burst
altitude and yield, and the damage-probability transition for each class.

## Arkangel dam breach flood

Given a reservoir of **130000000** m^3 behind a
**75.0** m head, the Froehlich (1995) regression gives a peak breach
outflow of **31760** m^3/s. The Ritter wave front advances at
**54.2** m/s, reaching the facility **8.0** km
downstream in **2.5** min with an asymptotic peak inundation
of **33.3** m — a severity ratio of **3.333** against
the facility elevation, rated **extreme**.

![Ritter dam-break flood wave](../../figures/flood_wave.png){#fig:flood_wave width=100%}

## Downstream inundation stations

The breach hydrograph reports the front-arrival time, the asymptotic peak
depth, and the flood-risk rating at every monitored station downstream of the
dam:

| Station | Distance (km) | Arrival (min) | Peak depth (m) | Risk |
|---|---|---|---|---|
| **facility** | **8.0** | **2.5** | **33.3** | **extreme** |
| **town** | **12.0** | **3.7** | **33.3** | **extreme** |
| **bridge** | **20.0** | **6.1** | **33.3** | **extreme** |

The frictionless Ritter asymptote gives every station the same peak depth
**33.3** m (**0.4444**H, independent of distance), so the
differentiating quantity is the front-arrival time: the facility, nearest the
dam, is the first to be inundated by the **extreme**-rated wave.

## Access-control posture

The **4** layered defense-in-depth cascade yields a
**0.987** probability of detecting an intruder at least once,
an expected response time of **6.3** min, and a
composite security score of **89.3** (out of 100).

## Orbital platform

The weapon rides a circular orbit of radius **6671** km
(**300** km altitude) with a period of
**90.4** min and speed **7.7** km/s. From the
target, the platform stands at a **18.8**-degree elevation
over a **6.5**-degree central angle
(**797.7** km slant range) and remains above a
**5.0**-minute usable pass — the detonation window.

## Coupling and shielding

At the facility the envelope field reaches **10617**
V/m. A **3.2** m effective antenna couples
**34218** V ($\approx$**684** A into a
**50** Ohm load) — a kilovolt-class conducted threat.
In contrast, the skin depth at the representative
**100** MHz E1 frequency is only
**0.008** mm in the
**aluminum** shield; a
**0.10** mm enclosure provides
**192.3** dB of
shielding, reducing the penetrated field to **0.00**
V/m and leaving a **13.5** dB protection margin against the
military withstand level.

## Regional power-network resilience

![Regional grid resilience](../../figures/grid_resilience.png){#fig:grid_resilience width=100%}

The **5**-node, **6**-line regional network
loses the nodes **town_a, relay** to certain failure. It serves an
expected **4.8** MW of the
**17.0** MW critical load (**28.4**\%),
with a worst-case load reliability of **0.000** and a
minimum of **2** redundant routes per critical load.
The mission-critical facility keeps a **0.402** survival
probability over **3** edge-disjoint paths — the
hardened hydro source and a redundant interconnection are what keep it on the
board.

## Breach outflow hydrograph

A breach **164.7** m wide releases the reservoir as a
volume-conserving triangular hydrograph lasting **136.4**
min at a mean outflow of **15880** m^3/s. The flood sweeps all
**3** monitored stations; the farthest,
**20.0** km downstream, is reached in
**6.1** min.
