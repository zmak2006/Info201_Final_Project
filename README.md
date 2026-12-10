# The Halon Question: Atmospheric Halon-1211 and Polar-Cap Ozone, 2003–2020

A Quarto dashboard that asks whether Halon-1211 concentrations at Alert, Nunavut, declined under the Montreal Protocol's "banking" regime, and whether that decline is associated with polar-cap ozone recovery.

## Dashboard

To view the dashboard: https://zmak2006.github.io/Info201_Final_Project/AC-8%20Data%20Analysis%20and%20Dashboard.html

## Overview

Halons are brominated ozone-depleting substances used in fire-suppression systems. Unlike CFCs, they were controlled under the Montreal Protocol through "banking" and recycling rather than a production ban, because fire safety cannot be switched off overnight. This project asks three questions of a joined daily dataset:

- **RQ1 — Trend:** Has Alert Halon-1211 concentration declined over the matched July 2003 – June 2020 window, or has it plateaued?
- **RQ2 — Association:** Is there an association between Halon-1211 and polar-cap ozone on days where both are measured, and does its sign match the expectation that lower halon loading accompanies higher ozone?
- **RQ3 — Seasonality:** Is there seasonality in polar-cap ozone and in Halon-1211?

## Data

Two public datasets are joined on the sampling date.

| Dataset | Source | Resolution | Records used |
|---|---|---|---|
| NOAA HATS Halon-1211 flask data (Alert station, 82.5°N) | [NOAA GML HATS](https://gml.noaa.gov/data/data.php) | Irregular flask samples | 1,273 daily Alert values |
| NASA Ozone Watch NH polar-cap ozone | [NASA Ozone Watch](https://ozonewatch.gsfc.nasa.gov/meteorology/NH.html) | Daily | 6,167 daily values |

The inner join on `date` gives **769 matched days** from **2003-07-03 to 2020-06-25**. Halon sampling is irregular (roughly one sample every eight days), so the matched series is sparse rather than continuous.

Data are not included in this repository. To reproduce, download the following files into the project root:

- `HAL1211_GCMS_flask.txt` from the NOAA HATS archive
- `to3capn_YYYY_toms+omi+omps.txt` for 2003–2019 from NASA Ozone Watch


## Methods

- **Join.** Both sources are parsed to a `Date`, aggregated to one value per day with `group_by(date) |> summarize(mean(...))`, and joined with `inner_join()` on `date`. A `year_month` column is created with `floor_date()` because RQ3 groups by calendar month.
- **RQ1.** OLS trend of `h1211_ppt` on `as.numeric(year_month)`; slope reported per month, estimated on the 769 daily rows.
- **RQ2.** Faceted line plot and an interactive `plotly` scatter; Pearson correlation reported as descriptive because daily values are autocorrelated.
- **RQ3.** Boxplots by calendar month; for halon, values are de-trended by subtracting each year's mean before plotting, because the multi-decade decline otherwise dominates the seasonal signal. A month-by-year heatmap shows the seasonal structure, using `geom_tile()` and `scale_fill_gradient2()` for the halon residuals.


## Findings

- **RQ1.** Halon-1211 at Alert declined steadily from about 4.4–4.5 ppt in 2003–2006 to about 3.2 ppt by 2020. The slope is negative and highly significant (p < 0.001). The early decline is slow, consistent with halon's multi-decade atmospheric lifetime.
- **RQ2.** No clear evidence that falling halon accompanies rising ozone. The raw correlation is confounded by ozone's strong seasonal cycle and halon's steady decline.
- **RQ3.** Polar-cap ozone shows a strong, consistent seasonal cycle (peak February–April, minimum August–October). Halon-1211 shows a small seasonal cycle only after the trend is removed (about ±0.05 ppt), in phase with ozone.

## Limitations

- Seventeen years is a short window for a chemical with a multi-decade lifetime.
- Arctic ozone varies strongly with the polar vortex and stratospheric temperatures.
- Surface halon takes years to reach the stratosphere, so ozone may respond later than the matched-day comparison allows.
- Only one halon (Halon-1211) and one station (Alert) are represented.

## License

Code in this repository is released under the MIT License. The NOAA and NASA datasets are public domain and remain subject to their own terms of use.
