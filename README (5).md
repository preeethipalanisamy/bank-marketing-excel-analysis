# Bank Marketing Campaign Performance Analysis (Excel)

An Excel-based business analysis of a Portuguese bank's term-deposit
marketing campaigns. The workbook turns campaign-contact records into an
interactive performance dashboard, formula-driven ad hoc analysis,
data-quality checks, and an assumption-led what-if scenario.

## Project objective

The analysis investigates where historical marketing outreach converted
more effectively and where repeated contact effort showed lower observed
conversion. It is designed as an analyst workbench: users can explore
segments, compare them with the overall conversion benchmark, adjust
analysis controls, and test illustrative scenarios directly in Excel.

**This is an Excel-only project.** The interactive dashboard and
analysis are contained in the workbook; no Tableau dashboard is
included.

## Dataset and analytical scope

-   **Source:** UCI Bank Marketing dataset (`additional-full` version),
    as identified in the workbook.
-   **Original records:** 41,188 campaign-contact records.
-   **Records retained:** 41,176 after removing 12 exact duplicate rows
    across the 21 source fields.
-   **Observed period:** May 2008--November 2010, as documented in the
    workbook.
-   **Outcome:** Whether the contacted record resulted in a term-deposit
    subscription (`y` = yes/no).
-   **Unit of analysis:** A campaign-contact record, not a unique
    customer. The source workbook does not provide a customer
    identifier.

The analysis is descriptive. Segment-level differences are associations
in historical data and should not be interpreted as proof that a
channel, customer characteristic, or contact frequency caused a
subscription.

## Workbook contents

The workbook `Bank_Marketing_Excel_Analyst_Workbook_v1.xlsx` contains
ten sheets:

  -----------------------------------------------------------------------
  Sheet                               Purpose
  ----------------------------------- -----------------------------------
  **Executive Summary**               Key findings, recommendations,
                                      important caveats, and a workbook
                                      guide.

  **Dashboard**                       Interactive channel selector,
                                      headline KPIs, and four embedded
                                      charts.

  **Analysis**                        Formula-driven segment comparisons,
                                      conversion rates,
                                      confidence-interval margins, and a
                                      same-month channel comparison.

  **Scenario**                        Editable what-if assumptions,
                                      estimated sign-up changes, and a
                                      sensitivity grid.

  **Controls**                        Editable analysis thresholds, age
                                      and contact-frequency bands, and
                                      workbook colour conventions.

  **Cleaning Log**                    Documented preparation steps, row
                                      reconciliation, and data-quality
                                      profile.

  **Clean Data**                      Analysis-ready table with three
                                      formula-derived fields.

  **Raw Data**                        Preserved source records before
                                      duplicate removal.

  **Checks**                          Thirteen reconciliation and
                                      integrity checks.

  **Dictionary & KPIs**               Field definitions, KPI
                                      calculations, interpretation notes,
                                      and an optional future Tableau
                                      hand-off reference.
  -----------------------------------------------------------------------

## Key findings

The following figures are taken from the workbook's current calculated
results.

  Measure                                            Result
  ------------------------------------------------ --------
  Campaign-contact records analysed                  41,176
  Term-deposit subscriptions                          4,639
  Overall conversion rate                            11.27%
  Cellular conversion rate                           14.74%
  Telephone conversion rate                           5.23%
  Previous-campaign success conversion               65.11%
  Conversion after one contact                       13.04%
  Conversion for records with 6 or more contacts      5.49%

### Interpretation

1.  **Previous campaign success is a strong historical signal.** Records
    with a previous successful campaign outcome converted at 65.11%,
    compared with 11.27% overall. This segment represents only 1,373
    records, or about 3.3% of the analysed volume.
2.  **Higher contact frequency is associated with lower conversion.**
    The observed rate declines from 13.04% for one contact to 5.49% for
    records with six or more contacts. This does not establish that
    additional calls cause lower conversion.
3.  **Cellular has a higher overall observed conversion rate than
    telephone.** However, 85% of telephone contacts occurred in May and
    June. The workbook therefore also compares channels within the same
    month; cellular has the higher rate in seven of the ten observed
    months. This remains observational, not a causal channel-effect
    estimate.
4.  **May accounts for a large share of activity but has a relatively
    low conversion rate.** It represents about one-third of records and
    converts at approximately 6.4%.

The workbook's recommendations are therefore framed as hypotheses to
test---for example, prioritising warm re-contacts, reviewing
repeated-attempt policies, and testing channel allocation through a
controlled pilot.

## Data preparation and analytical methods

The workbook documents the following preparation and analysis choices:

-   Preserves the original source records in `Raw Data`.
-   Removes exact duplicate rows using all 21 original fields; 12 rows
    are removed.
-   Retains the recorded `unknown` category values rather than imputing
    them.
-   Retains `pdays = 999` as the source code meaning that the contact
    had not previously been made; it is not treated as 999 elapsed days.
-   Adds three formula-driven fields: `subscription_flag`, `age_group`,
    and `contact_frequency_group`.
-   Uses editable thresholds and segmentation bands from the `Controls`
    sheet.
-   Calculates conversion as subscriptions divided by campaign-contact
    records, and displays segment denominators alongside rates.
-   Includes normal-approximation 95% confidence-interval margins using
    a 1.96 multiplier.
-   Excludes `duration` from targeting insights because call duration is
    only known after the call and would introduce post-contact
    information leakage.

The current workbook reports **ALL PASS** across its 13 integrity
checks, including row reconciliation, segment totals, subscription
totals, blank-cell checks, and conversion-rate bounds.

## Interactive use

Open the workbook in Microsoft Excel and:

1.  Start with **Executive Summary** for the business question, headline
    findings, and interpretation cautions.
2.  Open **Dashboard** and change the channel dropdown in cell `D6` to
    compare Cellular and Telephone against the overall benchmark.
3.  Use **Analysis** to inspect segment counts, subscriptions,
    conversion rates, differences from the overall rate, and
    confidence-interval margins.
4.  Open **Controls** to review the minimum sample-size threshold and
    the age/contact-frequency bands. The workbook explains which cells
    are intended to be edited.
5.  Use **Scenario** to adjust the highlighted assumptions and inspect
    the sensitivity grid. Treat the output as an illustrative scenario,
    not a forecast.
6.  Review **Cleaning Log** and **Checks** to understand and audit the
    preparation process.

The workbook uses Excel formulas and named ranges. Open it in a desktop
version of Microsoft Excel and allow calculation on opening so
formula-driven outputs reflect the workbook's current inputs.

## Scenario model: important limitation

The `Scenario` sheet estimates a possible change in the number of
subscriptions under user-editable assumptions about redeploying repeated
contacts and shifting some telephone volume to cellular. The displayed
result is not a measured business outcome, causal estimate, revenue
forecast, or ROI calculation. The workbook adds the two lever estimates
together; it does not model possible overlap between records affected by
both levers (for example, telephone records that also have six or more
contacts). The source does not contain campaign cost, deposit
balance/value, or a customer identifier. Use the sensitivity grid and
validate any operational idea with a controlled pilot before making
decisions.

## Limitations

-   The data is historical (May 2008--November 2010) and relates to a
    Portuguese bank; it is not a current market benchmark.
-   The unit of analysis is a campaign-contact record, not a unique
    customer.
-   No customer ID is available, so customer-level deduplication or
    longitudinal customer analysis cannot be performed.
-   No campaign cost or deposit value is available; ROI, revenue, and
    profitability cannot be calculated.
-   Channel selection and contact frequency may be influenced by
    campaign practices and customer characteristics. Observed
    differences are not causal effects.
-   `duration` is post-contact information and is excluded from
    targeting recommendations.
-   Month is stored as a categorical month field without a complete
    date, so it should not be treated as a continuous time series.
-   Small segments have less precise conversion estimates; use the
    record counts and confidence-interval margins when interpreting
    them.

## Tools and skills demonstrated

-   Microsoft Excel: structured data tables, formulas, named ranges,
    data validation, conditional formatting, interactive dashboard
    design, and scenario analysis.
-   Business analysis: KPI definition, segment comparison,
    campaign-performance diagnosis, and recommendation framing.
-   Data quality: duplicate handling, unknown-value treatment, row
    reconciliation, and integrity checks.
-   Statistical interpretation: conversion rates, sample-size awareness,
    and confidence-interval margins.
-   Analytical judgement: avoiding causal claims, recognising
    post-contact leakage, and separating scenario assumptions from
    observed results.

## Repository contents

Keep the repository focused on the Excel deliverable:

-   `Bank_Marketing_Excel_Analyst_Workbook_v1.xlsx`
-   `README.md`

No separate chart image files are required because the dashboard charts
are embedded in the workbook.
