# Pendency of Court Cases: Crimes against Women and Children

Analysis of the extent and pattern of court pendency for crimes against women and children in India: where cases stall between investigation, prosecution and trial, how old pending trials are, how Fast Track Special Courts perform, and what measures could reduce delay.

Every dataset is **real, public Government of India data** from the Open Government Data Platform ([data.gov.in](https://data.gov.in)): NCRB *Crime in India* tables and Rajya Sabha answers. Every random step uses one fixed seed (`SEED` in `src/common.py`), so results are reproducible.

## Run it

```bash
pip install -r requirements.txt
python src/topic2_court_pendency.py      # -> outputs/topic2/
```

## Repository layout

```
data/raw/topic2_pendency/             6 source CSVs (unaltered downloads)
data/processed/                       integrated master table, OLAP cube (long format), semi-structured JSON
src/common.py                         seed, entity resolution (State/UT names, regions), Tufte theme,
                                      shared analysis and chart helpers
src/topic2_court_pendency.py          end-to-end pipeline
outputs/topic2/figures/               300-dpi charts and the executive dashboard
outputs/topic2/console_output.txt     full console log
outputs/topic2/veracity_audit.json    data-quality checks
outputs/topic2/results.json           key result tables
```

## Techniques covered

| Area | Techniques |
|------|-----------|
| Lifecycle & exploration | problem formulation, hypotheses H1–H4, universe/sample, CSV + semi-structured JSON (`json_normalize`), veracity audit |
| Pre-processing | mean / median / k-NN / regression imputation (masking experiment with RMSE), Z-score & Tukey IQR outliers, binning smoothing, multi-source schema integration, entity & conflict resolution, Pearson r & χ² redundancy, leakage-free `sklearn.Pipeline` (contrasted with two leaky designs) |
| Reduction & transformation | PCA, Haar wavelets, parametric (log-linear) regression, k-Means prototypes, stratified sampling, robust (median/IQR) normalisation, entropy-based supervised discretisation, OLAP roll-up / drill-down / slice / dice / pivot |
| Visualisation | histogram, ECDF, box, violin, stratification, correlation heatmap, one-way ANOVA (+ Levene, Kruskal-Wallis), multi-panel executive dashboard following Tufte's principles |

## Data sources

| File | Source |
|------|--------|
| `ncrb_caw_conviction_pendency_2016_2020.csv` | Rajya Sabha Session 256 – conviction rate & court pendency %, crime against women |
| `cac_court_disposal_state_2022_NCRB_4A6.csv` | NCRB Table 4A.6 – State/UT-wise court disposal, crime against children, 2022 |
| `cac_court_disposal_crimehead_2022_NCRB_4A5.csv` | NCRB Table 4A.5 – crime-head-wise court disposal, crime against children, 2022 |
| `ipc_pending_trial_age_2020_NCRB_18A7.csv` | NCRB Table 18A.7 – period of cases pending trial under IPC, 2020 |
| `ftsc_disposal_rate_oct2023_RS262.csv` | Rajya Sabha Session 262 – FTSC rate of disposal, Oct 2023 |
| `ftsc_pendency_conviction_trialtime_2025_RS270.csv` | Rajya Sabha Session 270 – FTSC pendency, conviction rate, average trial time |
