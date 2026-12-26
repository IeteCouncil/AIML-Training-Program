# PRD: Socioeconomic Estimation from Satellite Imagery

**Working name:** NightLens · **Status:** Draft v0.1 · 26 December 2026
Targets and timeline are proposals to confirm.

## 1. Summary

Estimate living standards (household wealth) and energy consumption for places using night-time lights, extended with daytime imagery, and show how certain each estimate is.

## 2. Users and goals

| User | Need |
|---|---|
| Researcher or NGO | Fill gaps between surveys |
| Planner | See under-electrified areas |
| Student | A reproducible study |

**Goals:** maps at district or cluster level with uncertainty; an honest comparison of night lights against day imagery.
**Non-goals:** household or individual predictions, automated allocation of aid, credit or insurance scoring, causal claims.

## 3. ML framing

| Task | Unit | Target | Type |
|---|---|---|---|
| A: Living standard | Survey cluster | Asset wealth index | Regression |
| B: Energy consumption | State or district | Electricity consumption per person | Regression with few samples |

Task A follows the approach of [Jean et al., 2016](https://pubmed.ncbi.nlm.nih.gov/27540167/), which covered Malawi, Nigeria, Rwanda, Tanzania and Uganda ([Stanford project](http://sustain.stanford.edu/predicting-poverty/)).

**Key lesson:** night lights alone separate poorer areas badly, because dark places look alike. Jean et al. trained a CNN to predict night-light intensity from **daytime** images, then used those features to predict poverty. Night lights serve as cheap training labels.

## 4. Data

| Data | Detail | Access |
|---|---|---|
| [VIIRS annual night lights](https://eogdata.mines.edu/products/vnl/) | About 500 m, 2012 onward | Earth Observation Group; many products are CC BY 4.0 |
| Landsat or Sentinel-2 daytime | 30 m or 10 m | Google Earth Engine (registration) |
| [DHS surveys](https://dhsprogram.com/data/available-datasets.cfm) (India: NFHS) | Wealth index and cluster GPS | Registration and approval; apply in week 1 |
| [SustainBench](https://arxiv.org/abs/2111.04724) | Ready-made imagery and labels benchmark | Public |
| Official electricity statistics | State or district consumption | Check availability and definitions per year |
| Gridded population | Per-person normalisation | Open products such as WorldPop |

### Data cautions
- DHS cluster coordinates are deliberately displaced for privacy (by kilometres, more in rural areas). Use image windows large enough to absorb this, and never try to reverse it.
- Match image year to survey year.
- DMSP and VIIRS night lights are different sensors; do not mix them without calibration.
- Gas flares, fires and snow glare are not prosperity. Mask them.
- Lit area is not consumption: industry, streetlights and off-grid solar distort it.

### Preparation
Cloud-free median composites → clip a window around each cluster (about 6.7 km) → compute radiance statistics (sum, mean, median, max, standard deviation, lit fraction) → log-transform → normalise on training data.

## 5. Modelling

| Stage | Model |
|---|---|
| B0 | Regional mean |
| B1 | Linear model on mean log night light |
| B2 | Gradient boosting on light statistics, population, terrain |
| M1 | CNN on night-light tiles |
| M2 | CNN on daytime imagery, pretrained |
| M3 | Transfer: predict night-light bins from day imagery, then ridge regression on features |
| M4 | Two-branch fusion of day and night |

For Task B, the sample is small (dozens of states), so use regularised linear or boosted models on aggregated features, not a deep network.

## 6. Validation design

- **Spatial block cross-validation**; nearby clusters must not straddle folds.
- **Leave-one-state-out** (or one-country-out): does it transfer?
- **Time test:** train on an earlier year, predict a later one.
- Test urban and rural separately; overall scores can hide weak rural performance.

## 7. Metrics and targets

| Metric | Proposed target |
|---|---|
| R² on cluster wealth, spatial CV | ≥ 0.55 |
| Spearman rank correlation at district level | ≥ 0.70 |
| R² on rural clusters only | Report; no target until baselines exist |
| 90% interval coverage | 85–95% |
| Electricity model error | Beat a population-only baseline |

## 8. Pipeline

```mermaid
flowchart LR
    N[Night lights] --> F[Features and tiles]
    D[Day imagery] --> F
    P[Population] --> F
    S[Survey labels] --> T[Train with spatial CV]
    F --> T
    T --> Pm[Predictions and intervals]
    Pm --> W[Web map and report]
```

**Stack:** Earth Engine, rasterio, geopandas, PyTorch, scikit-learn, LightGBM, Folium or MapLibre.

## 9. Requirements

| ID | Requirement | Priority |
|---|---|---|
| F1 | Choropleth of estimates by district | Must |
| F2 | Uncertainty layer beside every estimate | Must |
| F3 | View the light and day imagery for an area | Should |
| F4 | Change over years | Should |
| F5 | CSV and GeoJSON download of aggregates | Could |

## 10. Risks and ethics

| Risk | Mitigation |
|---|---|
| Estimates used to deny services | Intended-use statement; no individual scoring |
| Bias against dark rural areas | Separate rural evaluation |
| Delayed survey approval | Start with SustainBench |
| Saturation or blooming of lights | Log transform, daytime features |
| Restricted survey data leaking | Do not commit raw data; publish aggregates only |

## 11. Milestones (8 weeks)

1. Apply for data; download lights
2. EDA and light-consumption correlation
3. B0–B2
4. M1 and M2
5. M3 and M4
6. Transfer and time tests, uncertainty
7. Map app
8. Report

## 12. Great ideas

- **Residual map:** places far brighter or darker than expected are worth investigating.
- **Electrification tracker** for villages over time.
- **Festival and outage analysis** using monthly composites.
- **Explain a district** with the features that drove its estimate.
- **India case study** with leave-one-state-out results.

## 13. Done when

Night-only and day-plus-night models are compared under spatial validation, and every map value carries uncertainty.

## 14. Implementation plan

### Dataset schema
| Field | Meaning |
|---|---|
| cluster_id, survey_year | Unit and time |
| state, district, urban_rural | Grouping and subgroup tests |
| lat, lon | Displaced survey coordinates |
| wealth_index, households | Label and its sample size |
| nl_mean, nl_sum, nl_std, lit_fraction | Light features |
| population | Normalisation |
| fold | Spatial block assignment |

Weight clusters by the number of surveyed households.

### Flow of work
```text
request data → define region and years → export composites → mask flares
→ join labels → assign spatial folds → baselines → CNNs → fusion → uncertainty → map
```

### Experiment matrix
| ID | Experiment | Decision |
|---|---|---|
| E1 | Each light statistic alone | Simplest useful signal |
| E2 | Window size 3, 6.7, 10 km | Robustness to displacement |
| E3 | Night only, day only, both | Core research answer |
| E4 | Annual vs. multi-year median | Noise reduction |
| E5 | Random vs. spatial CV | Show the inflation from leakage |
| E6 | Leave-one-state-out | Transferability |

### Uncertainty
Use quantile gradient boosting or an ensemble with conformal calibration on held-out spatial blocks. Widen or suppress estimates where the input lies outside the training range.

### Repository
```text
nightlens/
├── configs/   ├── data/ (git-ignored)
├── src/{export,features,models,eval,maps}/
├── tests/     └── reports/
```

### Tests
No spatial block spans two folds; image year matches survey year; rasters and boundaries share a projection; missing pixels are handled.

## Open questions

Which country and years? Is energy consumption or living standard the priority? Is GPU compute available?
