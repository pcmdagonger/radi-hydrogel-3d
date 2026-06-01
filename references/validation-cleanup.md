# Validation and Cleanup

## Required Numerical Checks

Before reporting a successful 3D hydrogel simulation, verify:

- Study solved through the requested final time, commonly 48 h.
- Output interval is fine enough for day-night transitions, commonly 0.5 h.
- Interpolation functions are evaluated correctly:
  - `solar_meas(12)` should be near nighttime value if the measured data says night.
  - `rh_meas(12)` should match the parsed humidity table.
- Top boundary processes are active on `sel_top`, not on side faces.
- `T`, `w_local`, `w_loss`, `water_mass_density`, `G_solar`, `RH`, `m_dot_evap`, and `m_dot_abs` have nontrivial ranges.
- Daytime or high-solar intervals show evaporation/drying.
- Nighttime or humid intervals show LiCl adsorption or recovery when the material model includes LiCl.

For 48 h, 0.5 h spacing, expect 97 exported time rows including both endpoints.

## Required Model-Tree Checks

Use MCP or Java inspection when available:

- Physics list contains:
  - `Heat Transfer in Solids - 3D hydrogel`
  - `Moisture Transport in Porous Media - LiCl hydrogel`
  - If requested for GUI multiphysics: `Moisture Transport interface for Heat and Moisture coupling`
- Multiphysics list contains:
  - `Heat and Moisture multiphysics coupling - LiCl hydrogel`
- Porous TDS features include:
  - `SpeciesProperties`
  - `PorousMedium`
  - `NoFlux`
  - `init`
  - `Continuity`
  - Top `FluxBoundary`
- Result plots include:
  - Temperature
  - Water content
  - Water loss
  - Water saturation
  - Water mass density surface, kg/m^3
  - Water mass density slices, kg/m^3

If a direct Java call such as `hm1.selection().entities()` returns empty after using a named selection, export the model to Java and confirm it contains:

```java
model.component("comp1").selection().create("sel_domain_hydrogel", "Box");
model.component("comp1").selection("sel_domain_hydrogel").set("entitydim", 3);
model.component("comp1").multiphysics("hm1").selection().named("sel_domain_hydrogel");
model.component("comp1").multiphysics("hm1").set("Moist_physics", "moist");
```

Also verify that the named selection itself resolves to domain `[1]`.

## Result Tables

Export two compact CSVs when possible:

- `volume_averages_licl_day_night_cycle_48h_0p5h.csv`
- `weather_surface_terms_licl_day_night_cycle_48h_0p5h.csv`

Include calendar-time helper columns:

- elapsed time from the start timestamp.
- continuous calendar day or day index.
- local clock hour.

Create a separate human-readable time mapping CSV when users need to know which date a solver time corresponds to.

## Cleanup Rules

After the final MPH is saved and verified:

Delete:

- `.class`
- `.status`
- `.recovery`
- temporary Java inspection files
- temporary test MPH files
- obsolete intermediate MPH files
- batch logs unless the user asks to keep logs
- generated TXT interpolation duplicates if retained CSV files exist

Keep:

- Final checked MPH.
- Original measured Excel files.
- Retained interpolation CSV files.
- Time mapping CSV if created.
- Final exported result CSVs if they help the user inspect trends.

If a file cannot be deleted because it is locked by COMSOL GUI or MCP, tell the user which file is locked and that it can be deleted after closing the model.

Use PowerShell-native deletion on Windows:

```powershell
Get-ChildItem -LiteralPath $dir -Force -File |
  Where-Object { $keep -notcontains $_.Name } |
  Remove-Item -Force
```

Do not use destructive recursive cleanup unless the resolved absolute target path is verified.
