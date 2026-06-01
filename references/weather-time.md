# Weather Interpolation and Time Mapping

## Measured Weather Files

When the user provides measured outdoor data, parse and retain these files:

- Solar irradiance, usually `solar.xls` or `solar.xlsx`.
- Wind speed, usually `wind speed.xls` or similar.
- Relative humidity, usually `humidity.xls` or similar.

Create retained CSV files in the model output folder:

- `measured_weather_48h.csv`
- `measured_solar_48h.csv`
- `measured_wind_48h.csv`
- `measured_humidity_48h.csv`

Keep these CSV files unless the user explicitly asks to delete them.

## COMSOL Interpolation

If file-based interpolation from CSV or TXT is unreliable in COMSOL Java batch mode, use internal interpolation tables:

```java
model.func().create("solar_meas", "Interpolation");
model.func("solar_meas").set("source", "table");
model.func("solar_meas").set("table", new String[][]{{"0","729"},{"0.5","886"}});
model.func("solar_meas").set("funcname", "solar_meas");
model.func("solar_meas").set("nargs", "1");
model.func("solar_meas").set("interp", "linear");
model.func("solar_meas").set("argunit", "1");
model.func("solar_meas").set("fununit", "W/m^2");
```

Use `argunit = "1"` when the argument is dimensionless:

```text
time_h = t/1[h]
G_solar = max(0[W/m^2], solar_meas(time_h))
wind_speed = max(0[m/s], wind_meas(time_h))
RH = min(1,max(0,rh_meas(time_h)))
```

Using `argunit = "h"` with `solar_meas(time_h)` can make COMSOL interpret values incorrectly.

## Day-Night Variables

Prefer measured solar data over artificial day-night correction when measured data are available:

```text
solar_day_factor = min(1,G_solar/(800[W/m^2]))
night_factor = 1 - solar_day_factor
```

LiCl hygroscopic cycling variables used in the 3D model:

```text
T_evap_factor = min(3,max(0.3,exp(0.06[1/K]*(T-T_air))))
T_ads_factor = min(2,max(0.2,exp(-0.03[1/K]*(T-T_air))))
m_dot_evap = max(0[kg/(m^2*s)],2e-5[kg/(m^2*s)]*(1-RH)*(1+wind_speed/(1[m/s]))*solar_day_factor*T_evap_factor)
m_dot_abs = max(0[kg/(m^2*s)],8e-6[kg/(m^2*s)]*(RH-RH_abs_onset)/(1-RH_abs_onset))*night_factor*T_ads_factor
w_surface_eq_t = max(w_residual,min(w_max,w_surface_day*solar_day_factor+(w_surface_night_base+LiCl_sorption_gain*RH*T_ads_factor)*night_factor))
```

## Calendar-Time Mapping

COMSOL solution datasets normally show numeric solver time. Do not promise that the dataset dropdown can be changed to string labels. Instead:

1. State the calendar start time clearly.
2. Add model variables for elapsed time and local clock.
3. Export a mapping CSV.
4. Put calendar time in plot group labels.

For a simulation starting at `2026-06-01 00:00`:

- `t=0 h` maps to `2026-06-01 00:00`.
- `t=24 h` maps to `2026-06-02 00:00`.
- `t=48 h` maps to `2026-06-03 00:00`.

Useful variables:

```text
time_h = t/1[h]
elapsed_day = floor(time_h/24)
calendar_day_june2026 = sim_start_day + time_h/24
local_clock_h = mod(sim_start_hour + time_h, 24)
```

Use a separate `time_mapping_YYYYMMDD_48h_0p5h.csv` for human-readable strings:

```csv
elapsed_time_h,calendar_datetime,calendar_date,local_clock_h,day_index
0,2026-06-01 00:00,2026-06-01,0,1
0.5,2026-06-01 00:30,2026-06-01,0.5,1
48,2026-06-03 00:00,2026-06-03,0,3
```
