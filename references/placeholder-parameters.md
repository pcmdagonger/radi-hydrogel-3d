# Placeholder Parameters

Use measured material data when available. When material data are missing, use these placeholders only as explicit model assumptions.

## Geometry

```text
L_sample = 0.06[m]
W_sample = 0.06[m]
H_gel = 0.01[m]
A_exposed = L_sample*W_sample
V_gel = L_sample*W_sample*H_gel
```

## Hydrogel Thermal Properties

```text
rho_dry = 1200[kg/m^3]
rho_wet = 1050[kg/m^3]
Cp_dry = 1500[J/(kg*K)]
Cp_wet = 3800[J/(kg*K)]
k_dry = 0.20[W/(m*K)]
k_wet = 0.55[W/(m*K)]
```

## Porous and Moisture Parameters

Values used or referenced in the 3D work:

```text
porosity = 0.80
porosity_CEJ_2025 = 0.75
porosity_reflector_Science_2025 = 0.88
D_humid_air_ref = 2.5e-5[m^2/s]
D_porous_Bruggeman = D_humid_air_ref*porosity^(1.5)
k_porous_matrix = 1e-12[m^2]
D_water_eff = 5e-8[m^2/s]
k_moist_surface = 2e-7[m/s]
M_water = 18e-3[kg/mol]
```

`D_water_eff` is the conservative gel-scale effective diffusion used to preserve a visible 48 h bulk water response. `D_porous_Bruggeman` is a porous vapor-diffusion reference and can equilibrate too quickly if used directly for a hydrated LiCl gel.

For the companion `MoistureTransport` interface used by the `HeatAndMoisture` GUI node:

```text
Dw_moist_ref = D_water_eff
wc_moist_ref = c_w_initial*M_water
delta_p_moist_ref = 2e-11[kg/(m*s*Pa)]
mu_vrf_ref = 10
```

## LiCl Day-Night Sorption

```text
w_initial = 3.0
w_max = 6.0
w_residual = 0.20
w_surface_day = 1.6
w_surface_night_base = 2.3
LiCl_sorption_gain = 3.2
RH_abs_onset = 0.25
sorption_tau = 7200[s]
```

The key objective is qualitative and inspectable day evaporation plus night or high-RH adsorption, not final calibrated material prediction.

## Optical and Heat-Exchange Parameters

```text
R_solar = 0.92
T_solar = 0
alpha_solar = 1-R_solar-T_solar
epsilon_LWIR = 0.95
Hvap_eff = 2.43e6[J/kg]
Tinit = 293.15[K]
sigma_sb_user = 5.670374419e-8[W/(m^2*K^4)]
h_bottom = 0.5[W/(m^2*K)]
q_evap_max = 250[W/m^2]
```

Use:

```text
hconv = 8.3[W/(m^2*K)] + 2.5[W*s/(m^3*K)]*wind_speed
T_sky = T_air - 6[K]
```

## Concentration Conversion

```text
c_w_initial = rho_dry*(1-porosity)*w_initial/M_water
c_w_max = rho_dry*(1-porosity)*w_max/M_water
c_w_residual = rho_dry*(1-porosity)*w_residual/M_water
```

`water_mass_density = c*M_water` is the field to plot in `kg/m^3` for comparison to water mass-density cloud maps.
