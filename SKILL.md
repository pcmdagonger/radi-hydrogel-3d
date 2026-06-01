---
name: radi-hydrogel-3d
description: Build, revise, debug, and validate COMSOL 3D radiative evaporative hydrogel or LiCl hygroscopic radiative-cooling material simulations. Use when Codex needs to create or modify a 6 cm x 6 cm x 1 cm 3D MPH model, apply top-surface solar irradiation, couple heat transfer with porous moisture transport, use measured solar/wind/humidity Excel or CSV interpolation, produce temperature/water-content/water-mass-density cloud plots, add Heat and Moisture multiphysics tree nodes, map 48 h solver time to calendar time, or clean COMSOL status/recovery/class artifacts.
---

# Radi Hydrogel 3D

## Purpose

Use this skill to build and audit COMSOL 3D outdoor radiative evaporative hydrogel simulations with top-surface solar forcing, heat transfer, porous-media moisture transport, day-night evaporation and LiCl hygroscopic adsorption, and result checks.

## Core Workflow

1. Read local project context before modeling. Prioritize files and PDFs whose names or contents include `COMSOL`, `simulation_extraction`, `comsol_simulation_extraction`, `nano energy`, `hydrogel`, `LiCl`, `radiative`, `evaporation`, `moisture`, `weather`, `solar`, `humidity`, or `wind`.

2. Create or revise the COMSOL Java source first. Prefer a reproducible Java batch model over manual GUI changes. Keep the final MPH as the delivery artifact, but keep the Java source useful for re-running and debugging.

3. Use the 3D geometry unless the user explicitly requests a reduced model:
   - `L_sample = 0.06[m]`
   - `W_sample = 0.06[m]`
   - `H_gel = 0.01[m]`
   - Block position at `[0, 0, 0]`
   - Top boundary selection is the only solar/moisture exposed surface: `z = H_gel`.

4. Add heat transfer first, then moisture transport, then multiphysics coupling:
   - `HeatTransfer` for the hydrogel thermal field.
   - `DilutedSpeciesInPorousMedia` for equivalent water concentration `c` and kg/m^3 water-density plots.
   - Optional COMSOL tree node `HeatAndMoisture` with a companion `MoistureTransport` interface so the GUI no longer shows water transport as `none`.

5. Use measured weather data when provided. Parse Excel files for solar irradiance, wind speed, and relative humidity into retained CSV files. If COMSOL file interpolation mis-parses CSV/TXT, use internal interpolation tables and set `argunit` to `"1"` when the argument is `time_h = t/1[h]`.

6. Make coupling inspectable. Include a variable group named `Multiphysics coupling - heat moisture`. Thermal evaporation must depend on moisture state, and moisture exchange must depend on radiation, humidity, wind, and temperature.

7. Solve 48 h with 0.5 h output spacing for day-night studies unless the user specifies otherwise:
   - `dt_out = 0.5[h]`
   - `t_end = 48[h]`
   - `tlist = range(0,dt_out,t_end)`

8. Validate numerically before reporting. Export or evaluate time traces for `T`, `T_air`, `RH`, `G_solar`, `w_local`, `w_loss`, `water_mass_density`, `m_dot_evap`, and `m_dot_abs`. Confirm daytime drying and nighttime or humid-period re-adsorption are visible.

9. Map solver time to calendar time. If the simulation starts at `2026-06-01 00:00`, then `t=48 h` is `2026-06-03 00:00`. Add model variables and an external mapping CSV when the user needs human-readable dates.

10. Clean only disposable COMSOL artifacts after successful delivery. Remove `.class`, `.status`, `.recovery`, temporary test Java/MHP/log files, and obsolete intermediate MPH files. Keep the final MPH, original measured Excel files, and retained interpolation CSV files unless the user asks otherwise.

## References

Read only the reference file needed for the current task:

- `references/model-pattern.md`: core 3D model structure and COMSOL Java feature names.
- `references/weather-time.md`: measured weather interpolation and 48 h calendar-time mapping.
- `references/validation-cleanup.md`: result checks, plot requirements, and cleanup rules.
- `references/placeholder-parameters.md`: placeholder parameters from the 3D task and literature extraction.

## Common Failure Modes

- Solar applied to a side boundary instead of the top surface. Check the top selection is `z = H_gel`.
- COMSOL interpolation uses hours incorrectly. If the function argument is `time_h = t/1[h]`, set interpolation `argunit` to `"1"`, not `"h"`.
- `HeatAndMoisture` shows water transport as `none`. Add a `MoistureTransport` physics interface for the GUI coupling node; keep the physically validated water-density field in `DilutedSpeciesInPorousMedia`.
- A multiphysics coupling node warns about empty selection. Use a named 3D domain selection such as `sel_domain_hydrogel` and point the coupling node to it.
- A concentration boundary over-constrains a temperature-dependent moisture boundary. Prefer a top `FluxBoundary` with `J_surface_mol = k_moist_surface*(c_surface_eq_t-c)`.
- Do not report success just because a cloud plot exists. Check numerical ranges and day-night time trends.
