<div align="center">

<a href="./README.md">🇹🇷 Türkçe</a> | <b>🇬🇧 English</b>

</div>

# Solar PV PVsyst Simulations

Two grid-connected, MW-scale solar photovoltaic (PV) power plant simulations, performance reports, financial analyses, and techno-economic evaluations prepared in **PVsyst 8.1.2**.

> **Privacy note:** Prior to publication, real site names, latitude/longitude coordinates, and elevation values for both projects were anonymized and redacted from the project files, meteorological files, and PDF reports (`Site A`, `Site B`, `REDACTED`).

## Folder Structure

```text
solar-pv-pvsyst/
├── 01-fixed-tilt-1mw-ges/
│   ├── pvsyst/
│   │   ├── 01_Fixed_Tilt_1MW_GES_Project.PRJ
│   │   ├── Site_A_MN90.SIT
│   │   └── Site_A_MN90_SYN.MET
│   └── reports/
│       └── 01-fixed-tilt-1mw-pvsyst-report.pdf
├── 02-tracker-1.1mw-ges/
│   ├── pvsyst/
│   │   ├── 02_Tracker_1.1MW_GES_Project.PRJ
│   │   ├── 02_Tracker_1.1MW_GES_Project.VC0
│   │   ├── Site_B_MN90.SIT
│   │   └── Site_B_MN90_SYN.MET
│   └── reports/
│       ├── 02-tracker-1.1mw-pvsyst-report.pdf
│       └── 02-tracker-1.1mw-techno-economic-report.pdf
├── .gitignore
├── README.md
└── README.en.md
```

## Project Comparison Summary

| Parameter | Project 1 — Fixed-Tilt 1 MW PV Plant | Project 2 — Single-Axis Tracker 1.1 MW PV Plant |
| --- | --- | --- |
| **Location** | `Site A` (Turkey, anonymized) | `Site B` (Turkey, anonymized) |
| **Weather Data** | Meteonorm 9.0 dll (Sat=100%, Synthetic) | Meteonorm 9.0 dll (Sat=100%, Synthetic) |
| **Mounting Type** | Fixed plane (`30°` tilt / `0°` azimuth) | Horizontal N-S single-axis tracker (`±60°`) |
| **PV Module** | 1494 × `LR7-72HVH-670M` (670 Wp) | 1500 × `JKM-66HL5-BDV-735` (735 Wp) |
| **String Configuration** | 83 strings × 18 in series | 60 strings × 25 in series |
| **Total DC Power** | **1001 kWp** | **1103 kWp** |
| **Inverter** | 8 × `SUN2000-115KTL-M2` (920 kWac) | 4 × `LUNA2000-213KTL-H0` (852 kWac) |
| **DC / AC Ratio** | `1.09` | `1.29` |
| **Annual Energy (`E_Grid`)** | **1,691,159 kWh/year** | **1,294,349 kWh/year** |
| **Specific Yield** | **1,690 kWh/kWp/year** | **1,174 kWh/kWp/year** |
| **Performance Ratio (PR)** | **88.31%** | **41.95%** (revision required) |
| **Total Investment** | 635,000 EUR (`0.63 EUR/Wp`) | 351,000 USD (`0.32 USD/Wp`) |
| **Payback Period** | 3.7 years | 2.5 years |
| **LCOE** | 0.0057 EUR/kWh | 0.0143 USD/kWh |
| **NPV** | 2,796,123 EUR (27 years) | 3,096,355 USD (25 years) |
| **Net CO₂ Savings (30 years)** | 19,760.5 tCO₂ | 14,341.1 tCO₂ |

## 01 — Fixed-Tilt 1 MW PV Plant (`01-fixed-tilt-1mw-ges/`)

Grid-connected 1 MWp fixed-tilt reference design with a free horizon and no near shadings defined.

| File | Description |
| --- | --- |
| [`01-fixed-tilt-1mw-pvsyst-report.pdf`](01-fixed-tilt-1mw-ges/reports/01-fixed-tilt-1mw-pvsyst-report.pdf) | 12-page PVsyst V8.1.2 simulation, loss diagram, single-line diagram, financial, and CO₂ report (anonymized) |
| [`01_Fixed_Tilt_1MW_GES_Project.PRJ`](01-fixed-tilt-1mw-ges/pvsyst/01_Fixed_Tilt_1MW_GES_Project.PRJ) | PVsyst project file (coordinates and site name anonymized) |
| [`Site_A_MN90.SIT`](01-fixed-tilt-1mw-ges/pvsyst/Site_A_MN90.SIT) | Monthly meteorological summary / site file (anonymized) |
| [`Site_A_MN90_SYN.MET`](01-fixed-tilt-1mw-ges/pvsyst/Site_A_MN90_SYN.MET) | Meteonorm 9.0 hourly synthetic irradiance and temperature data (anonymized) |

**Key technical and financial highlights:**
- Global horizontal irradiation (`GlobHor`): **1,679.6 kWh/m²/year**, global incident in collector plane (`GlobInc`): **1,913.2 kWh/m²/year** (`+13.9%`), effective (`GlobEff`): **1,862.0 kWh/m²/year**.
- Module area: `4,036 m²` (cell area `3,563 m²`); at `50°C` operating point: `Pmpp = 937 kWp`, `Umpp = 756 V`, `Impp = 1,239 A`.
- Main losses: Temperature `-5.08%`, IAM `-2.68%`, mismatch `-2.00%`, inverter operation `-1.60%`, ohmic wiring `-1.04%`, nominal power clipping `-0.06%`.
- Financial assumptions: 27-year lifetime (starting 2027), `2.00%` inflation, `7.00%` discount rate, `0.12000 EUR/kWh` feed-in tariff (20-year guarantee, `+2.0%/year` escalation), `10,472.39 EUR/year` inflation-adjusted OPEX, **ROI `440.3%`**.

## 02 — Single-Axis Tracker 1.1 MW PV Plant (`02-tracker-1.1mw-ges/`)

Grid-connected 1.1 MWp design with a horizontal North-South single-axis solar tracker (`±60°`) and its accompanying techno-economic component analysis report.

| File | Description |
| --- | --- |
| [`02-tracker-1.1mw-pvsyst-report.pdf`](02-tracker-1.1mw-ges/reports/02-tracker-1.1mw-pvsyst-report.pdf) | 12-page PVsyst V8.1.2 simulation, loss diagram, single-line diagram, financial, and CO₂ report (anonymized) |
| [`02-tracker-1.1mw-techno-economic-report.pdf`](02-tracker-1.1mw-ges/reports/02-tracker-1.1mw-techno-economic-report.pdf) | 3-page Turkish techno-economic and component analysis report (anonymized) |
| [`02_Tracker_1.1MW_GES_Project.PRJ`](02-tracker-1.1mw-ges/pvsyst/02_Tracker_1.1MW_GES_Project.PRJ) | PVsyst project file (coordinates and site name anonymized) |
| [`02_Tracker_1.1MW_GES_Project.VC0`](02-tracker-1.1mw-ges/pvsyst/02_Tracker_1.1MW_GES_Project.VC0) | PVsyst simulation variant (anonymized) |
| [`Site_B_MN90.SIT`](02-tracker-1.1mw-ges/pvsyst/Site_B_MN90.SIT) | Monthly meteorological summary / site file (anonymized) |
| [`Site_B_MN90_SYN.MET`](02-tracker-1.1mw-ges/pvsyst/Site_B_MN90_SYN.MET) | Meteonorm 9.0 hourly synthetic irradiance and temperature data (anonymized) |

**Key technical and financial highlights:**
- Global horizontal irradiation (`GlobHor`): **1,926.6 kWh/m²/year**, global incident on tracker plane (`GlobInc`): **2,798.6 kWh/m²/year** (`+45.3%`), effective (`GlobEff`): **2,776.6 kWh/m²/year**.
- Module area: `4,660 m²` (cell area `4,366 m²`); at `50°C` operating point: `Pmpp = 1,022 kWp`, `Umpp = 947 V`, `Impp = 1,080 A`.
- Financial assumptions: 25-year lifetime (starting 2027), `2.00%` inflation, `0.00%` discount rate, `0.11000 USD/kWh` feed-in tariff (20-year guarantee), `4,484.24 USD/year` inflation-adjusted OPEX, **IRR `39.51%`**, **ROI `882.2%`**.

> **Engineering note (PR = 41.95%):** The PR value calculated for the single-axis tracker design is well below the typical PV plant range (`75%–85%`). The PVsyst loss diagram highlights two primary causes for this drop:
> 1. **Inverter nominal power clipping: `-36.69%`**
> 2. **Inverter voltage threshold loss: `-26.93%`** — the `50°C` operating voltage of the 25-module series string (`Umpp = 947 V`) falls below the `1100–1500 V` MPPT operating window of the selected `LUNA2000-213KTL-H0` inverter (dropping PR to `0.14–0.15` during summer months).
>
> This issue is also flagged as a revision warning in the techno-economic report; string length and inverter matching should be re-optimized in the next design iteration.

## Notes and Compatibility

- **PVsyst version:** All project, site, and meteorological files were created with **PVsyst V8.1.2**. The PDF reports were exported in PVsyst evaluation/trial mode.
- **Re-running anonymized files:** For privacy, the `Latitude`, `Longitude`, and `Altitude` fields in the `.PRJ`, `.VC0`, `.SIT`, and `.MET` files have been replaced with `[REDACTED]`. To re-run the simulations in PVsyst, simply reassign the Geographical Site definition to your target location.
