# Production Performance Dashboard

A Power BI dashboard that tracks production output, quality, downtime and material cost across machines and shifts.

![Production Performance Dashboard](Screenshot.png)

## Project overview

Manufacturing teams need to know how much they produce, where quality is lost and what causes machines to stop. This project brings production, inspection, defect, downtime and cost data into a single dashboard so these can be checked at a glance.

## Workflow

1. **Data cleaning (Excel):** Cleaned and prepared the raw data.
2. **Data loading (Power BI):** Imported the data into Power BI Desktop.
3. **Measures (DAX):** Created the KPI calculations.
4. **Visualisation:** Built the charts, KPI cards and filters.
5. **Analysis:** Summarised the main findings and possible actions.

## Objective

To answer these questions:

- How much is being produced, by machine and by month?
- How many batches pass inspection, need rework or fail?
- Which defect types cause the most defective units and downtime?
- How does material cost differ between shifts?

## Key metrics

| Metric | Value |
|---|---|
| Total batches | 6,000 |
| Total produced units | 3,778K |
| Defective rate | 5.74% |
| Plan attainment | 92.88% |

### What the metrics mean

- **Total batches:** Number of production batches.
- **Total produced units:** Units produced across all batches.
- **Defective rate:** Defective units as a share of produced units.
- **Plan attainment:** Actual production compared with planned production.

## Key insights

- **Machines:** M05 produced the most units (0.40M) and M08 the fewest (0.33M).
- **Monthly trend:** Production peaked in May (0.35M) and was lowest in February (0.27M).
- **Inspection:** Only 38.65% of batches passed. 36.83% needed rework and 24.52% failed.
- **Defects:** Dimensional Error led with 57K defective units, followed by Burr / Rough Edge with 43K.
- **Downtime:** The same two defect types had the most downtime, at 50K and 41K minutes.
- **Material cost:** The morning shift had the highest cost (₹0.48bn), followed by evening (₹0.39bn) and night (₹0.27bn).

## Recommendations

- **Tackle Dimensional Error first.** It leads in both defective units and downtime, so check machine calibration, tooling and measurement methods.
- **Investigate rework and failures.** 61.35% of batches did not pass at inspection.
- **Review the February dip** to see whether it came from fewer working days, downtime or lower demand.
- **Compare cost per unit by shift.** Total material cost alone does not show which shift is most efficient.
- **Close the plan gap.** Plan attainment is 7.12 points below 100%.

## Dashboard visuals

| Visual | What it shows |
|---|---|
| Units Produced by Machine | Output of each machine |
| Monthly Production Trend | Change in production over the months |
| Batch Inspection Results | Share of Pass, Rework and Fail |
| Defective Units by Defect Type | Which defects affect the most units |
| Downtime (Minutes) by Defect Type | Downtime linked to each defect |
| Material Cost by Shift | Material spend per shift |

## Dashboard features

- Filters for shift, machine and product
- KPI cards
- Charts for machine output, monthly trend, inspection results, defects, downtime and material cost

## Files

| File | Description |
|---|---|
| [Production Performance.pbix](Production%20Performance.pbix) | Power BI dashboard |
| [production_Performance.csv](production_Performance.csv) | Production dataset |
| [mfg_machines.csv](mfg_machines.csv) | Machine dataset |
| [Screenshot.png](Screenshot.png) | Dashboard preview |

## How to use

1. Download or clone this repository.
2. Open `Production Performance.pbix` in Power BI Desktop.
3. Use the filters to explore by shift, machine or product.

## Tools used

- Microsoft Excel (data cleaning)
- Power BI Desktop (dashboard)
- DAX (KPI measures)
