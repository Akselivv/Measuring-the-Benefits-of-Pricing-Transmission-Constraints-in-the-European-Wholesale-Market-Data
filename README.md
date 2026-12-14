# Model inputs: European nodal electricity market model, 2023–2025

This folder holds the inputs of the nodal (LMP) model as the model uses them, after all processing. It accompanies the paper's appendix ("Modelling assumptions", `appendix_assumptions.tex`), which describes how each table was built.

It does **not** hold the hourly ENTSO-E series (generation, load, forecasts, flows, prices). Those come directly from the ENTSO-E Transparency Platform; see "Data not included" below. Fuel and carbon price series are not included either. The daily marginal cost of every fossil unit is included instead.

All files are CSV (UTF-8, comma-separated, `.` decimal). `mc_daily.csv.gz` is gzip-compressed. Every file covers 2023–2025.

## Contents

| File | Rows | Content |
|---|---|---|
| `network/nodes.csv` | one per bus | location, voltage, synchronous area, demand share per year |
| `network/branches.csv` | one per branch | lines, transformers, HVDC links and converters: rating and susceptance |
| `plants/units.csv` | one per unit | every generating unit in the model in 2023–2025, with its bus, cost parameters and the years it is in the model |
| `marginal_costs/mc_daily.csv.gz` | unit × day | fuel, carbon and total marginal cost of every coal, lignite and gas unit |
| `marginal_costs/mc_summary.csv` | technology × year | capacity-weighted averages (appendix tables) |
| `marginal_costs/mc_lignite_by_country.csv` | country × year | lignite costs by country |
| `dispatch/constraints.csv` | one per setting | every network, demand, dispatch and market setting of the simulation |
| `appendix_assumptions.tex` | | the appendix text |

## Network

### `network/nodes.csv`
| Column | Unit | Description |
|---|---|---|
| `bus_id` | | bus number, as in `branches.csv` and `units.csv` |
| `lon`, `lat` | degrees (WGS84) | location |
| `country` | | country |
| `voltage_kv` | kV | voltage level |
| `demand_share_<year>` | share | the bus's share of its country's hourly demand |

The demand share comes from a raster of electricity demand (total demand, 2019) intersected with the buses' service areas (the method is in the paper). Shares are then capped: a bus keeps at most 0.7 × the capacity of its connections at the country's peak hour, and the excess goes to buses within 50 km. The shares of each country sum to 1. They are static within a year.

### `network/branches.csv`
| Column | Unit | Description |
|---|---|---|
| `branch_id` | | row of the PTDF matrix |
| `bus0`, `bus1` | | buses at the two ends |
| `type` | | `line`, `transformer`, `link` (HVDC) or `converter` |
| `voltage` | kV | voltage of a line (`transformer` for transformers) |
| `rating_mw` | MW | thermal limit used in the model, after all adjustments |
| `susceptance_s_380kv` | S | susceptance on the 380 kV base: min(1/(x·length), 1) per circuit × circuits × (U/380)² for lines; S_n/(0.1·380²) for transformers; 0.5 for HVDC links and converters |

Parallel elements between the same two buses are merged into one branch (ratings and susceptances add up). HVDC links are modelled as branches with a fixed susceptance, so the Nordic and Baltic systems and Continental Europe form one network with one power balance. The source network is the OSM-based European high-voltage grid (220 kV and above) of Xiong et al. (2025), prepared for PyPSA-Eur **[to fill in: Zenodo record, version, ODbL attribution]**. The United Kingdom, Ireland and Croatia are excluded; their buses and branches are not in the files.

The network is the same in all three years.

## Power plants

### `plants/units.csv`
One row per unit in the model in at least one year; `in_2023`, `in_2024`, `in_2025` say which. The 2023 fleet also has five nuclear plants that the register dates as retired in 2023: the German reactors Emsland, Isar and Neckarwestheim (closed April 2023), and Blayais and St Laurent in France. Stations with unit data in the Global Energy Monitor trackers are split into their generating units (names ending in ` #1`, ` #2`, …; `station` gives the original station).

| Column | Unit | Description |
|---|---|---|
| `unit_id` | | unit number, the same in every year (key to `mc_daily.csv.gz`) |
| `name`, `station` | | unit name; station it belongs to (split stations only) |
| `country`, `fuel`, `technology` | | as in the plant register, after corrections |
| `capacity_mw` | MW | net capacity |
| `bus` | | bus the unit injects at (`nodes.csv`) |
| `lat`, `lon` | degrees | location |
| `tech` | | technology used for the heat rate (e.g. CCGT, OCGT, subcritical) |
| `commissioning_year` | | year of the unit or station, where known |
| `pemmdb_class` | | ENTSO-E PEMMDB efficiency class the heat rate was bounded by, if any |
| `heat_rate_btu_kwh` | Btu/kWh | heat rate after the age adjustment (gas: gross calorific value basis, as the TTF price) |
| `efficiency` | share | 3412.14 / heat rate, on the same basis |
| `ef_t_per_tj` | tCO₂/TJ | emission factor of the fuel |
| `ef_t_per_mwh_el` | tCO₂/MWh | emissions per MWh of electricity = heat rate × emission factor |
| `fuel_key` | | fuel price applied: `gas_NL_TTF`, `coal` (API2), `lignite_<country>`, `fixed_<€/GJ>` |
| `param_source` | | where the heat rate came from (see below) |
| `gem_plant` | | matched Global Energy Monitor plant |
| `name_shared` | TRUE/FALSE | another unit has the same name and fuel; the model gives such units their capacity-weighted MC |
| `mc_default` | €/MWh | fixed offer price of units without an estimated MC (nuclear 5, hydro 5, wind −5, solar −20, biomass 10, waste 10, oil 200, …) |
| `dispatch_rule` | | how the unit is dispatched (see `constraints.csv`) |
| `in_2023`, `in_2024`, `in_2025` | TRUE/FALSE | the unit is in the model that year |

`param_source` values:
- `gem_match`, `gem_unit`: technology and commissioning year from Global Energy Monitor (station or unit). The heat rate follows the efficiency-by-year lines of Egerer et al. (2014), kept within the PEMMDB range.
- `+pemmdb`: the age adjustment applied.
- `pypsa_tech_default`: gas units without a match: EIA heat rate of their technology.
- `gem_country_mean`, `class_default`: coal units without a match: the country's capacity-weighted mean, or the Sargent & Lundy default.
- `+override`: set in the plant corrections (Estonian oil shale: 33% efficiency, 101 tCO₂/TJ, 1.5 €/GJ).

Sources: the plant register is powerplantmatching (Gotzens et al. 2019) as used by PyPSA-Eur **[to fill in: version]**, with the corrections listed in the appendix. Unit data come from the Global Energy Monitor Global Coal Plant Tracker and Global Oil and Gas Plant Tracker (CC BY 4.0) **[to fill in: release dates]**.

## Marginal costs

### `marginal_costs/mc_daily.csv.gz`
| Column | Unit | Description |
|---|---|---|
| `date` | | day (the model uses the day's value in every hour) |
| `unit_id` | | unit (`units.csv`) |
| `mc_fuel` | €/MWh | heat rate × fuel price |
| `mc_carbon` | €/MWh | heat rate × emission factor × EUA price |
| `mc` | €/MWh | total marginal cost |

The fuel prices are the TTF day-ahead price for gas (all countries), API2 CIF ARA for hard coal (24 MMBtu/t, 1.0813 USD/EUR) and fixed lignite costs (Germany 0.83 €/GJ, other countries 2.5 €/GJ). The EUA price is the daily EU ETS price. With `mc_carbon`, `ef_t_per_mwh_el` from the unit table gives back the daily EUA price, and `mc_fuel` with the heat rate the fuel price.

### `mc_summary.csv`, `mc_lignite_by_country.csv`
Capacity-weighted averages over each year (column `year`) by technology (hard coal, lignite, gas combined cycle, gas open-cycle turbine, gas steam turbine, gas engines) and, for lignite, by country: heat rate (mean, min, max), efficiency, emission factor, fuel, carbon and total cost, and the share of capacity with an age-adjusted heat rate. These are the numbers of the appendix tables.

## Dispatch constraints

### `dispatch/constraints.csv`
Columns: `group` (network, demand, supply, market), `parameter`, `value`, `description`. The settings are the same in all three years. The main ones:

- **Ramp limits:** 20% of capacity per hour for hard coal and lignite; 40% for gas.
- **Commitment (two-stage):** coal and lignite units are committed in the day-ahead stage (with forecast load and wind/solar). In real time they run between their minimum load (hard coal 30%, lignite 40%) and capacity if committed. Stations without unit data are committed in blocks of at most 500 MW.
- **Nuclear:** 90–100% of observed national output each hour, with 2% headroom below the month's peak.
- **Hydro:** reservoir hydro's daily energy at most the observed one, per country. Run-of-river at observed output. Pumped storage within the observed national net output each hour.
- **Wind and solar:** at most observed output, curtailable.
- **Oil, waste, bioenergy:** observed national output, spread over units by capacity.
- **Coal caps:** hard coal and lignite per country and hour at most 1.1 × the month's highest observed hour. Hard coal of all countries per day at most 1.5 × observed.
- **Borders:** each border's flow within the month's highest observed flow in each direction, plus 100 MW.
- **Prices:** −500 to 4000 €/MWh.

Observed values are ENTSO-E Transparency Platform data for the same hour (not included here).

## Data not included

| Data | Source | Use |
|---|---|---|
| Actual generation per production type (16.1.B&C) | ENTSO-E Transparency Platform | demand, hydro, nuclear, wind, solar and must-run limits; comparison |
| Actual generation per unit (16.1.A) | ENTSO-E Transparency Platform | comparison |
| Total load and day-ahead forecast (6.1.A, 6.1.B) | ENTSO-E Transparency Platform | day-ahead demand |
| Wind and solar day-ahead forecasts (14.1.D) | ENTSO-E Transparency Platform | day-ahead wind / solar |
| Cross-border physical flows (12.1.G) | ENTSO-E Transparency Platform | border limits, flows to excluded countries |
| Day-ahead prices (12.1.D) | ENTSO-E Transparency Platform | comparison |
| TTF gas, API2 coal, EUA prices | **[to fill in: providers]** | marginal costs (included as `mc_daily`) |
| Demand raster | **[to fill in]** | demand shares (included in `nodes.csv`) |

## Citation
**[to fill in: paper citation; Zenodo DOI of this release]**
