# Novaya Zemlya bora event catalogues
     
The six reanalysis catalogues provide regional estimates. Each reanalysis row describes one downslope wind episode on the Barents Sea coast of Novaya Zemlya, detected independently in ERA5 (hourly) or CARRA-East (three-hourly). Choose `combined` for archipelago-wide statistics. The north and south catalogues describe regional events that can overlap in time.

## Reanalysis event identification

Coastal 10 m winds must exceed the upstream 850 hPa wind speed over the Kara Sea. Wind directions must fall within 45° of 105° in the south or 157° in the north, and within 45° of 135° upstream. The spatial coverage threshold is 30% of the selected coastal domain. For the combined catalogue it applies across the combined coastal area. Conditions must persist for at least 12 consecutive hours. Qualifying periods separated by less than 72 hours are merged.

## Malye Karmakuly station catalogue

The original Malye Karmakuly (MK) downslope windstorm event series comes from Shestakova, A. A., Toropov, P. A., and Matveeva, T. A. (2020b). Climatology of extreme downslope windstorms in the Russian Arctic. *Weather and Climate Extremes*, 28, 100256.

The station file uses the same temporal criteria as the reanalysis catalogues (minimum duration of 12 hours and merging of episodes separated by less than 72 hours). Wind and temperature parameters were calculated from Malye Karmakuly observations in the [AISORI station archive](http://aisori-m.meteo.ru/waisori/index0.xhtml). The release reproduces the event intervals and parameter values from `12h_72h_bora_Anna_with_params.csv`. During 1991–2016, 557 station events began. Use the southern-domain reanalysis catalogues for comparison.

Each station row gives the start and end times and the following observational fields. Empty cells indicate missing values.

| Station column | Source field | Quantity |
|---|---|---|
| `peak_wind_time` | `max_wspd_day` | Timestamp of peak wind speed. |
| `peak_wind_speed_m_s` | `max_wspd` | Peak station wind speed (m/s). |
| `station_wind_speed_summary_m_s` | `med_wspd` | Event wind speed summary (m/s). |
| `period_peak_wind_speed_m_s` | `max_wspd_period` | Peak wind speed for the period as reported in the source file (m/s). |
| `station_temperature_difference_c` | `t2_diff` | Station air temperature difference (°C). |
| `station_temperature_summary_c` | `med_t2_Bar` | Event air temperature summary at the station (°C). |

## Files

Dates below give the first event start and last event end. The ERA5 release includes events overlapping the manuscript study period beginning in January 1979. Its final year is partial.

| Catalogue | Events | First start | Last end |
|---|---:|---|---|
| [bora_events_carra_north.csv](data/bora_events_carra_north.csv) | 494 | 1991-01-04 | 2024-12-31 |
| [bora_events_era5_north.csv](data/bora_events_era5_north.csv) | 314 | 1979-01-06 | 2025-04-27 |
| [bora_events_carra_south.csv](data/bora_events_carra_south.csv) | 541 | 1991-01-04 | 2024-12-26 |
| [bora_events_era5_south.csv](data/bora_events_era5_south.csv) | 692 | 1979-01-26 | 2025-04-27 |
| [bora_events_carra_combined.csv](data/bora_events_carra_combined.csv) | 629 | 1991-01-04 | 2024-12-31 |
| [bora_events_era5_combined.csv](data/bora_events_era5_combined.csv) | 725 | 1979-01-06 | 2025-04-27 |
| [downslope_windstorm_events_malye_karmakuly_12h_72h.csv](data/downslope_windstorm_events_malye_karmakuly_12h_72h.csv) | 1,022 | 1967-01-03 | 2017-06-28 |

## Reanalysis variables

Files use UTF-8, comma separators and timestamps in `YYYY-MM-DD HH:MM:SS` format. Blank cells indicate unavailable values. Surface heat flux fields occur only in ERA5 files. Flux values retain the sign used in the event catalogues.

| CSV column | Original field | Definition |
|---|---|---|
| `event_start_time` | `start_time` | First timestamp of the event. |
| `event_end_time` | `stop_time` | Last timestamp of the event. |
| `duration_days` | `duration` | Elapsed event duration in days. |
| `median_wind_speed_10m_m_s` | `med_wspd` | Event median 10 m wind speed (m/s). |
| `peak_wind_speed_10m_m_s` | `max_wspd` | Event peak 10 m wind speed (m/s). |
| `peak_wind_time` | `max_wspd_day` | Timestamp of peak wind speed. |
| `median_air_temperature_2m_barents_k` | `med_2t_Bar`, `med_t2m_Bar` | Event median 2 m air temperature on the Barents Sea side (K). |
| `median_air_temperature_2m_kara_k` | `med_2t_Kara`, `med_t2m_Kara` | Event median 2 m air temperature on the Kara Sea side (K). |
| `air_temperature_2m_barents_minus_kara_k` | `med_2t_grad`, `med_t2m_grad` | Barents minus Kara 2 m temperature contrast (K). |
| `air_temperature_2m_barents_end_minus_start_k` | `med_2t_diff`, `med_t2m_diff` | Barents Sea 2 m air temperature at event end minus its value at event start (K). Positive values indicate warming. |
| `median_surface_sensible_heat_flux_w_m2` | `med_sshf` | Event median surface sensible heat flux (W/m²). |
| `peak_surface_sensible_heat_flux_w_m2` | `max_sshf` | Event peak surface sensible heat flux (W/m²). |
| `peak_sensible_heat_flux_time` | `max_sshf_day` | Timestamp of peak sensible heat flux. |
| `median_surface_latent_heat_flux_w_m2` | `med_slhf` | Event median surface latent heat flux (W/m²). |
| `peak_surface_latent_heat_flux_w_m2` | `max_slhf` | Event peak surface latent heat flux (W/m²). |
| `peak_latent_heat_flux_time` | `max_slhf_day` | Timestamp of peak latent heat flux. |

## Source reanalyses

The reanalysis event catalogues derive from Copernicus Climate Change Service reanalysis fields available through the Climate Data Store.

- ERA5 [single levels](https://doi.org/10.24381/cds.adbb2d47) and [pressure levels](https://doi.org/10.24381/cds.bd0915c6).
- CARRA-East [single levels](https://doi.org/10.24381/cds.713858f6) and [pressure levels](https://doi.org/10.24381/cds.e3c841ad).
