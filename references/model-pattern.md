# COMSOL 3D Model Pattern

## Geometry and Selections

Use a 3D block for the sample:

- `L_sample = 0.06[m]`
- `W_sample = 0.06[m]`
- `H_gel = 0.01[m]`
- Block size: `{"L_sample", "W_sample", "H_gel"}`
- Block position: `{"0", "0", "0"}`

Create named selections:

- `sel_top`: boundary selection at `z = H_gel`, entity dimension 2.
- `sel_bottom`: boundary selection at `z = 0`, entity dimension 2.
- `sel_domain_hydrogel`: domain selection for the whole block, entity dimension 3.

Use loose box bounds such as `-1e-6[m]` and `L_sample+1e-6[m]` to avoid missing faces through floating-point tolerance.

## Heat Transfer

Create heat transfer as:

```java
model.component("comp1").physics().create("ht", "HeatTransfer", "geom1");
model.component("comp1").physics("ht").label("Heat Transfer in Solids - 3D hydrogel");
```

Top heat flux should combine absorbed solar heat, convection, and evaporative cooling:

```text
q_top_heat_coupled = alpha_solar*G_solar + hconv*(T_air-T) - q_evap_coupled
```

Add long-wave radiation separately on `sel_top` with `SurfaceToAmbientRadiation`, emissivity `epsilon_LWIR`, and a documented sky-temperature approximation such as `T_sky = T_air - 6[K]`.

Do not divide surface heat or mass fluxes by exposed area when they already have area-flux units.

## Porous Moisture Transport

Use porous diluted species for the physically inspected water-density field:

```java
model.component("comp1").physics().create("tds", "DilutedSpeciesInPorousMedia", "geom1");
model.component("comp1").physics("tds").label("Moisture Transport in Porous Media - LiCl hydrogel");
model.component("comp1").physics("tds").field("concentration").field("c");
model.component("comp1").physics("tds").field("concentration").component(new String[]{"c"});
```

Default porous TDS features in COMSOL 6.3 include:

- `sp1`: species properties.
- `porous1`: porous medium.
- `nflx1`: no flux.
- `init1`: initial values.
- `dcont1`: continuity.

Useful variables:

```text
w_local = c*M_water/(rho_dry*(1-porosity))
w_loss = w_initial - w_local
water_mass_density = c*M_water
theta_water = max(0,min(1,c/c_w_max))
moisture_activity = max(0,min(1,(w_local-w_residual)/(w_initial-w_residual)))
```

Prefer top moisture flux over top concentration constraint:

```java
model.component("comp1").physics("tds").create("fluxTop", "FluxBoundary", 2);
model.component("comp1").physics("tds").feature("fluxTop").selection().named("sel_top");
model.component("comp1").physics("tds").feature("fluxTop").set("species", "1");
model.component("comp1").physics("tds").feature("fluxTop").set("J0", "J_surface_mol");
```

Use:

```text
J_surface_mol = k_moist_surface*(c_surface_eq_t-c)
c_surface_eq_t = rho_dry*(1-porosity)*w_surface_eq_t/M_water
```

This avoids solver conflicts from a temperature-dependent `c = c0(T)` boundary constraint.

## Heat and Moisture Multiphysics Node

If the user wants a visible COMSOL multiphysics coupling node, add a companion moisture interface:

```java
model.component("comp1").physics().create("moist", "MoistureTransport", "geom1");
model.component("comp1").physics("moist").label("Moisture Transport interface for Heat and Moisture coupling");
```

Then add:

```java
model.component("comp1").multiphysics().create("hm1", "HeatAndMoisture", 3);
model.component("comp1").multiphysics("hm1").label("Heat and Moisture multiphysics coupling - LiCl hydrogel");
model.component("comp1").multiphysics("hm1").selection().named("sel_domain_hydrogel");
model.component("comp1").multiphysics("hm1").set("Heat_physics", "ht");
model.component("comp1").multiphysics("hm1").set("Moist_physics", "moist");
model.component("comp1").multiphysics("hm1").set("includeLatentHeatSourceOnSurfaces", "0");
```

Keep `includeLatentHeatSourceOnSurfaces` off when latent heat is already handled by `q_evap_coupled`; otherwise evaporative cooling can be double-counted.

If the `MoistureTransport` interface destabilizes the solved model, keep the validated heat and porous-TDS fields active and only use `MoistureTransport` to make the multiphysics node explicit in the model tree. Document this modeling choice.

## Result Plots

Create or preserve these result groups:

- Temperature cloud plot at the final time.
- Water content cloud plot: `w_local`.
- Water loss cloud plot: `w_loss`.
- Water saturation cloud plot: `theta_water`.
- Water mass density surface plot: `water_mass_density`, unit `kg/m^3`.
- Water mass density slice plot: `water_mass_density`, unit `kg/m^3`.

Label final-time plots with calendar time when available, for example `2026-06-03 00:00`, not only `t=48 h`.
