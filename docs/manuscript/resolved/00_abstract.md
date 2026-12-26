# Abstract

**GoldenEye: ARKANGEL** (film identity **GOLDENEYE**, mission codename
**ARKANGEL**) is a deterministic special-agent mission software package that
models the coupled threat surfaces from the 1995 film *GoldenEye*: an orbital
electromagnetic-pulse (EMP) weapon and its orbital-platform delivery, the
electronics kill-radius it imposes on surface assets, the coupling and
shielding of sensitive infrastructure, the resilience of the regional power
network, and the security and breach-flood risk of the Arkangel dam facility.

The threat envelope is a documented conservative point-source model of a
high-altitude nuclear burst (**2000.0** kt at **300.0** km),
producing a nadir early-time field of **90125** V/m across a
line-of-sight footprint of radius **1978** km
(**12291795** km^2). Four electronics vulnerability classes
(**4** in total: **unprotected, commercial, military, legacy_tube**) are assessed: unprotected
microelectronics are destroyed over essentially the entire visible footprint
(**1978.0** km, **100.0**\% of it), while
MIL-STD-188-125-hardened and legacy vacuum-tube electronics require ever-higher
fields and survive to within **268.7** km of the burst or are
immune (**0.0** km).

For the Arkangel dam, the report combines the published Froehlich (1995)
breach-outflow regression with the Ritter (1892) instantaneous dam-break
solution. Given a reservoir of **130000000** m^3 behind a
**75.0** m head, peak outflow reaches **31760** m^3/s
with a wave front moving at **54.2** m/s; the facility
**8.0** km downstream faces a **33.3** m peak
inundation within **2.5** min — an overall **extreme**
risk. Defense-in-depth access control yields a **0.987**
detection probability and a **89.3** composite security score.

Beyond the envelope, the package deepens the model. The weapon rides a
circular orbital platform (period **90.4** min, speed
**7.7** km/s) that sees the target at a
**18.8**-degree elevation over
**797.7** km of slant range, with a
**5.0**-minute usable pass. At the facility the
envelope field of **10617** V/m couples
**34218** V onto a **3.2** m
effective antenna, yet a **0.008** mm-penetration
aluminium enclosure provides **192.3** dB of shielding and
reduces the penetrated field to **0.00** V/m. The
regional power grid (**5** nodes,
**6** lines) loses the nodes
**town_a, relay** and serves only
**28.4**\% of critical load; the mission-critical
facility retains a **0.402** survival probability over
**3** redundant paths. A breach hydrograph (average
width **164.7** m, duration **136.4** min)
sweeps all **3** monitored stations, the farthest
**20.0** km downstream arriving in
**6.1** min.

All results are closed-form, deterministic, and regenerable from source;
figures, data, and manuscript variables are produced by thin orchestration
scripts under `scripts/`.
