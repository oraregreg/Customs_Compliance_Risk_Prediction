# Customs Risk Predictive Project

Predictive risk scoring on synthetic customs clearance data (5,250 shipments, MEA region;
4,746 after cleaning): which shipments are likely to clear slowly, and which are likely to be
under-declared.

**Status: in progress.** Built step by step alongside a machine learning course.
Current stage: exploratory analysis complete, including significance tests and a feature shortlist.
Next: problem framing and evaluation metrics, then a time-based train/test design and the first models.
Progress, decisions and findings are logged in `PROJECT_LOG.md`.

## What is here so far
- `01_Data_Cleaning.ipynb`: cleaning of the raw file (5,250 to 4,746 rows)
- `02_Feature_Engineering.ipynb`: time features, licence flag, valuation-gap target
- `03_EDA.ipynb`: exploratory charts, chi-square significance tests and effect sizes (figures in `images/`)
- `03b_Interactive_Maps.ipynb`: interactive port and origin charts and maps (plotly)
- `environment.yml`: conda environment
- `PROJECT_LOG.md`: dated record of steps, numbers and decisions

## Findings from exploration (tested, not yet modelled)
- **Base rates.** About 26% of shipments clear slowly and 18% show a large valuation discrepancy.
  Accuracy would be misleading, so models are judged against these base rates.
- **Slow clearance** is driven mainly by port of entry, broker and origin. The four busiest ports
  clear slowly 30% to 34% of the time, against 13% to 21% for the other eight. Shipments from five
  higher-risk origins (China, India, Turkey, Vietnam, Thailand) clear slowly 30% of the time, against
  23% for the rest. Weekend entry adds about 6 points. A missing import licence nearly doubles the
  slow rate (48% against 26%), although only 50 shipments are affected.

  ![Port volume vs slow rate](images/12_port_volume_vs_slow.png)

- **Valuation discrepancy** is driven mainly by product type (HS section), supplier and origin.
  The discrepancy rate ranges from 13% to 28% across HS sections, and the higher-risk origin group
  runs at 22% against 16%. Port of entry shows no relationship.

  ![Discrepancy rate by origin](images/10_origin_discrepancy_map.png)

- **No timing pattern** beyond the weekend: no seasonality by month, and entry dates carry no time of day.
- Weight, volume, broker fee, incoterm and FTA claim show little or no link to either target.

**Method note.** Each feature was tested for significance (chi-square, with a Bonferroni correction
for 32 tests) and for effect size (the gap in rate between its categories). With about 4,700 rows,
small differences can be statistically significant without mattering in practice, so both are
reported. These results are descriptive. Feature selection for the models happens later, inside
cross-validation on the training data.