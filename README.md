# 3PL Performance Analysis

An Excel portfolio project examining 95,999 shipments across five third-party logistics providers and six route categories. The analysis compares delivery speed, SLA compliance and estimated fees, then examines weight mix, service commitments and directional lanes to explain the differences.

**[Open the interactive presentation](https://chithienchungiscoming.github.io/3PLs_Performance_Analysis/)**

**[Download the Excel workbook](3pl_performance_analysis.xlsx)**

The presentation includes route and metric selectors, carrier assessments, CSV export, speaker notes, fullscreen and light/dark modes. Use the arrow keys or the Previous and Next buttons to navigate. It also works offline when downloaded.

**Tools:** Microsoft Excel, XLOOKUP, INDEX/MATCH, IFS, Excel Tables, native PivotTables, charts, HTML, CSS and JavaScript.

**Context:** Educational analysis based on the FSCA E13 course exercise. The observation window covers August–September 2020.

## Business questions

- Which carriers deliver quickly and meet their service commitments within each route?
- How much do weight mix and Urban/Rural composition explain the observed differences?
- Which directional lanes support a targeted allocation trial?
- What data-quality and sample-coverage limitations affect the conclusions?

## Workbook previews

The images below are exported from the revised Excel workbook.

![Performance overview and delivery on-time chart](images/overview.png)

![Pickup, delivery and return SLA rates with eligible counts](images/service-performance.png)

## Findings and implications

1. **Estimated fees reflect weight mix under a shared tariff.** The fee calculation depends on route and weight band. Within a route, applying the same weight distribution produces the same estimated fee for every carrier. Carrier-specific quotes, surcharges and return costs are required for a procurement comparison.

2. **D's Intra city speed and compliance rankings differ because its service commitments are tighter.** Its average delivery leadtime is about 21.8 hours, while 99.5% of its Intra city shipments are Urban–Urban. Mean SLA is about 24.2 hours, compared with 42.9 hours for B. The presentation compares segment-specific and service-mix-standardized late rates.

3. **D's Special same region result is concentrated on HCM → HN.** This direction accounts for 709 of 712 shipments. Only three shipments travel in reverse. The observed performance supports a limited trial on the represented lane, followed by monitoring of delivery success, SLA compliance and returns.

4. **A's Cross region speed should be evaluated alongside failed deliveries.** Its valid successful deliveries average about 53.0 hours, but approximately 5.6% of all its Cross region shipments failed delivery. Successful-delivery leadtime alone omits this part of the customer experience.

5. **E's Special same region performance merits investigation.** Of 93 eligible deliveries, 58 are late, giving a late rate of 62.4%. Average delivery leadtime is about 92.3 hours. Matched-lane comparisons and event-level scans are needed to locate operational delays.

These findings support focused tests and further investigation. The dataset does not establish operational causality or verified financial savings.

## Calculation logic

### Location, route and estimated fee

State and district are combined into a readable lookup key for both endpoints. The lookup retrieves area and Urban/Rural classification from their respective reference columns. The area-pair matrix determines the route. The tariff uses four weight bands: ≤3 kg, >3–6 kg, >6–15 kg and >15 kg.

The English labels **Intra region (provincial)** and **Cross region (provincial)** correspond to the source categories ending in *tỉnh*. Original place names remain in Vietnamese for traceability.

### SLA and elapsed time

Delivery SLA follows the seller-state → buyer-state direction. The Urban–Urban column applies only when both endpoints are Urban. Return SLA assumes the reverse state pair, following the course reference.

Elapsed time is `(completion − start) × 24`, expressed in hours. Timestamp validity is checked before assigning an on-time or late label. Pickup compares calendar dates with the scheduled pickup date.

### Aggregation

Q3 and Q4 use native Excel PivotTables sourced from `ShipmentTable`. Rates use counts within the relevant eligible population. Chart tables retrieve PivotTable results with `GETPIVOTDATA`.

| Metric | Population and calculation |
|---|---|
| Pickup on-time rate | Ontime ÷ (Ontime + Late), for evaluated pickup shipments |
| Delivery on-time rate | Ontime ÷ (Ontime + Late), for valid successful deliveries with SLA |
| Return on-time rate | Ontime ÷ (Ontime + Late), for completed returns with valid timestamps and SLA |
| Late delivery rate | Late ÷ (Ontime + Late), within the selected carrier–route group |
| Average delivery leadtime | Mean numeric delivery leadtime among successful deliveries |
| Average estimated fee | Mean estimated fee across successful and failed deliveries |
| Average overdue hours | Mean of delivery leadtime minus SLA among valid late deliveries |

Grand totals use shipment-level counts or values. They are not unweighted averages of carrier percentages. Missing combinations remain unavailable, distinct from a genuine 0% rate.

## Data quality and reconciliation

- **11 delivered orders have conflicting event timestamps.** Their leadtime is marked `need_to_recheck`, and delivery status is `Review`. The primary delivery KPI excludes them, leaving **95,103 eligible deliveries**.
- The primary overall delivery on-time rate is **84.7734%**. Counting the 11 records as Late, as in the reference answer, gives **84.7635%** on **95,114 delivered records**. The carrier ranking is unchanged.
- **One return SLA is resolved after Unicode normalization of Hậu Giang.** The applicable reverse-direction SLA is 96 hours. This order has no return, so the return KPI is unaffected.
- The dataset contains **885 completed returns**, all associated with carriers A and D. Other carriers have no return sample in this extract.

The calculation checks cover 95,999 shipment records, weight-band boundaries, missing timestamps, Review classification and native PivotTable refresh after an input change.

## Assumptions and limitations

- The shared tariff has no stated currency. Fees are reported in exercise tariff units. Separate return and redelivery charges are not modeled.
- The short extraction window is concentrated near the final observation dates. Completion-window selection may affect both absolute rates and carrier rankings. Pickup cohorts with sufficient follow-up should be used for validation.
- Urban/Rural standardization addresses one aspect of composition. State pairs, weight and pickup timing can still differ.
- Explanations involving sorting capacity, congestion or departure cutoffs require scan-level and operational-load evidence.
- D has no observations in four route categories. Its actual commercial coverage cannot be inferred from those gaps.

## Workbook guide

| Sheet | Purpose |
|---|---|
| Overview | Headline results, interpretation and supporting volume counts |
| SLA Performance | Pickup, delivery and return rate/count PivotTables |
| Route Performance | Q4a averages, Q4b late rates and the route comparison chart |
| Drivers | Service-class mix, weight mix and directional-lane PivotTables |
| Method & Review | Definitions, assumptions, review queue and carrier assessments |
| Routing & Tariffs | Location keys, area matrix and weight-band tariffs |
| SLA Reference | Directional state-pair SLA values and lookup keys |
| Shipment Data | Input records, readable multiline formulas and analytical fields |

## How to use and update

1. Open the workbook in Excel with XLOOKUP and IFS support.
2. Start with Overview, then inspect the PivotTables and supporting calculations.
3. Add or edit records inside `ShipmentTable`. Confirm that calculated columns fill down.
4. Use **Calculate Now**, then **Refresh All** to update the PivotTables and linked charts.
5. Regenerate the HTML snapshot, preview images and README findings when results change.

The HTML contains aggregate data embedded at export time. It has no live connection to the workbook.

### Presentation controls

| Action | Control |
|---|---|
| Next / previous slide | Right / left arrow, Page Down / Page Up, or navigation buttons |
| First / last slide | Home / End |
| Contents | M |
| Speaker notes | N |
| Fullscreen | F |
| Light / dark theme | T |
| Close contents and notes | Escape |

## Repository structure

```text
3PLs_Performance_Analysis/
├── README.md
├── index.html
├── .nojekyll
├── 3pl_performance_analysis.xlsx
├── DEPLOY_GITHUB_PAGES_VI.md
└── images/
    ├── overview.png
    └── service-performance.png
```

The deployment guide retains its existing filename for compatibility. Its content is in English.

## Sources and attribution

Shipment inputs and reference tables originate from the FSCA E13 exercise. `e13_answer.xlsx` was used to validate the calculations, and `e13_presentation.html` informed the analytical questions and presentation approach. The portfolio includes recalculated metrics, explicit exception handling and additional composition checks.

Course data and materials remain subject to their provider's terms. This repository does not assert a redistribution license over third-party course materials.
