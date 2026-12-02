# 3PL Performance Analysis in Excel

An Excel portfolio project comparing five third-party logistics providers across delivery routes in Vietnam. The analysis brings together delivery speed, estimated shipping fees and service-level agreement (SLA) performance to identify where further operational review would be useful.

**Scope:** 95,999 shipment records · 5 carriers · 6 route categories  
**Tools:** Microsoft Excel, lookup and conditional aggregation formulas, native charts  
**Context:** Educational project developed from the FSCA course exercise; not a commercial consulting engagement.

**[Open the interactive dashboard](https://chithienchungiscoming.github.io/3PLs_Performance_Analysis/)**

Explore the analysis interactively by filtering routes and carriers, comparing performance metrics, and exporting the selected results as CSV.

[Download the Excel workbook](3pl_performance_analysis.xlsx)

## Business questions

- How do delivery speed and estimated shipping fee vary by carrier within the same route?
- Which carrier–route combinations have the highest late-delivery rates?
- How consistently do carriers meet scheduled pickup dates?
- Where is there insufficient shipment coverage to compare providers?

## Workbook previews

These images are rendered directly from the saved workbook content. They are static previews; the Excel workbook contains the formulas and editable chart.

### Delivery speed and estimated fee

The comparison covers the three routes specified in the exercise: **Intra city**, **Cross region** and **Special same region**.

![Average delivery leadtime and estimated shipping fee by carrier and route](images/carrier-comparison.png)

### Late delivery by route

The late-delivery analysis covers all six route categories. Missing carrier–route results remain blank rather than being presented as 0%.

![Late delivery percentages and clustered column chart for five logistics providers](images/late-delivery-by-route.png)

### Pickup performance

![Pickup on-time percentage by logistics provider](images/pickup-performance.png)

## Key findings

1. **Carrier D leads the observed Intra city speed and average-fee comparison.** Its average delivery leadtime is **21.83 hours**, and its average estimated fee is **1,760.85**, the lowest values among the five carriers on this route. However, its late-delivery rate is **26.39%**, compared with **11.73%** for Carrier B. Faster average delivery does not necessarily imply better SLA compliance; the underlying shipment and SLA mix matters.

2. **Carrier A is the fastest provider in the Cross region comparison.** It averages **52.98 hours**, versus **84.95 hours** for Carrier E. Carrier C has the lowest average estimated fee on this route, at **1,869.97**. These results describe different shipment groups, not a controlled price comparison for identical parcels.

3. **Carrier E's Special same region performance warrants investigation.** Its average delivery leadtime is **92.34 hours**, and **62.37%** of evaluated deliveries are late. This is a priority for further review of shipment characteristics, destination coverage and operational delays; the analysis does not establish a cause.

4. **Carrier D has limited route coverage in this dataset.** It has orders only in Intra city and Special same region. Blank results on the other four routes indicate absent observations, not perfect performance or proof that the carrier does not offer those services.

5. **Carrier D has the highest reported pickup on-time rate, at 94.70%.** This is an overall carrier comparison and does not adjust for differences in route or shipment mix.

## Methodology

### 1. Classify shipments and estimate fees

- Map seller and buyer states to areas using `XLOOKUP`.
- Match both state and city to classify locations as urban or rural.
- Use `INDEX` and `MATCH` to identify the route from the seller and buyer areas.
- Select an estimated fee from the route-and-weight tariff table using weight bands of **≤3 kg**, **>3–6 kg**, **>6–15 kg** and **>15 kg**.

### 2. Calculate SLA and actual leadtime

Delivery SLA is retrieved using seller state, buyer state and the urban/rural classification of both endpoints. Return SLA uses the reverse direction in the same reference table; this is an analytical assumption, not a separately documented return-service policy.

Excel date-time differences are multiplied by **24** to express elapsed time in hours. A recorded return-completion timestamp is used as evidence of a completed return; the source has no separate return-success status field.

### 3. Evaluate timeliness and aggregate results

Pickup is evaluated against the scheduled **date**, ignoring the time of day. Delivery and return leadtimes are compared with their respective SLAs. `COUNTIFS` produces status-based rates, while `AVERAGEIFS` calculates carrier–route averages.

| Metric | Calculation | Included observations |
|---|---|---|
| Average delivery leadtime | Mean of `(delivery completion − pickup completion) × 24` | Successfully delivered orders with a numeric delivery leadtime |
| Average estimated shipping fee | Sum of estimated fees ÷ number of orders with a numeric estimated fee | Both successful and failed deliveries in the selected carrier–route group |
| Pickup on-time rate | On-time pickups ÷ (on-time + late pickups) | Evaluated pickup shipments; dropoff shipments are excluded |
| Late delivery rate | Late deliveries ÷ (on-time + late deliveries) | Deliveries with an on-time or late label; blank labels are excluded |
| Return leadtime | `(return completion − return initiation) × 24` | Orders with both timestamps stored as numeric date-time values |

The average leadtime and average fee therefore do **not necessarily share the same denominator**. Late-delivery rate is not delivery-failure rate. Aggregate rates must be calculated from shipment counts, not by taking an unweighted average of carrier percentages.

## Assumptions and limitations

- Estimated fees use a **common route-and-weight tariff**. Average fee differences reflect shipment weight mix and do not establish carrier-specific pricing advantages.
- The fee unit/currency is not explicitly identified in the supplied tariff table, so no currency symbol is assigned here. These values are not confirmed paid costs and do not establish the cost of return shipping.
- Delivery-speed and delivery-SLA results exclude failed deliveries. They do not describe overall delivery success or the complete customer experience.
- The source route labels are retained, including `Intra region tỉnh` and `Cross region tỉnh`; these categories are not combined with their similarly named counterparts.
- Comparisons are descriptive and are not adjusted for all differences in shipment mix, geography or sample size. No financial savings or operational improvements have been validated.
- This project is based on course-provided data. The original data and course materials remain subject to their provider's terms; no third-party redistribution license is asserted by this repository.

## Workbook guide

| Sheet | Purpose |
|---|---|
| **Performance Overview** | Carrier–route comparisons, late-delivery table and chart, and written carrier assessments |
| **Pickup Performance** | Carrier-level pickup on-time summary |
| **Routing & Tariffs** | Location classification, route definitions and estimated shipping tariffs |
| **SLA Reference** | State-pair SLA lookup table and urban/rural rules |
| **Shipment Data** | Shipment records, derived classifications, leadtimes and timeliness flags |

Delivery and return calculations are available at shipment level. The dedicated carrier-level summary sheet presents pickup performance; it is not a complete pickup/delivery/return scorecard.

## How to use

1. Download [3pl_performance_analysis.xlsx](3pl_performance_analysis.xlsx) and open it in Excel with support for `XLOOKUP` and `IFS`.
2. Start with **Performance Overview**, then use the reference and shipment sheets to trace the calculations.
3. Review formulas in the formula bar; many are formatted across multiple lines for readability.
4. Before extending the dataset, update the bounded source ranges. Current aggregation formulas target shipment rows **2–96000** and do not automatically include newly appended rows.
5. Regenerate the preview images after changing workbook results; the README images do not update automatically.

## Repository structure

```text
3pl-performance-analysis/
├── README.md
├── 3pl_performance_analysis.xlsx
└── images/
    ├── carrier-comparison.png
    ├── late-delivery-by-route.png
    └── pickup-performance.png
```

## Skills demonstrated

- Translating operational rules into readable spreadsheet formulas.
- Multi-condition lookups and conditional aggregation.
- Defining metric populations and denominators explicitly.
- Comparing logistics performance within routes.
- Communicating findings through charts and evidence-based commentary.
