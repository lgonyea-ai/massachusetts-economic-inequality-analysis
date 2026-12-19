# Methodology

## Project Overview

This project examines county-level differences in poverty, unemployment,
and educational attainment across Massachusetts. The analysis uses
publicly available datasets, prepares and combines the data, and
presents selected measures in a Microsoft Power BI dashboard.

The project is descriptive and exploratory. It examines patterns and
associations across counties; it does not establish that educational
attainment causes changes in poverty or unemployment.

## Research Questions

1.  How does bachelor's degree attainment vary across Massachusetts
    counties?
2.  Is higher educational attainment associated with lower poverty
    rates?
3.  How does unemployment vary across Massachusetts counties, and how
    does it relate to educational attainment and poverty?

## Geographic Scope

The analysis focuses on the 14 counties of Massachusetts. County-level
records were used to compare socioeconomic measures across the state.

## Data Preparation

### 1. Data Collection

Three CSV datasets were collected for the project:

-   Poverty
-   Unemployment
-   Educational attainment

The original source, publisher, and reporting period for each file
should be documented in `data_sources.md`.

### 2. Data Cleaning

The datasets were prepared for analysis by reviewing:

-   County names and geographic identifiers
-   Missing or blank values
-   Duplicate records
-   Data types and numeric fields
-   Reporting years and periods
-   Percentage formats and denominators

Any exclusions, corrections, or transformations should be recorded here
so that the analysis can be reproduced.

### 3. County Matching and Integration

The datasets were combined at the county level. Geographic identifiers
were standardized before joining the tables. Where available, five-digit
county Federal Information Processing Standards (FIPS) codes can be used
to distinguish counties reliably.

The final integrated dataset should contain one appropriately matched
record per county for each measure and reporting period used in the
dashboard.

### 4. Measures

The dashboard examines three broad measures:

-   **Poverty:** The poverty measure and its population denominator
    should follow the definition in the original source.
-   **Unemployment:** The unemployment measure should follow the
    definition and reporting period in the original source.
-   **Educational attainment:** The analysis uses the percentage of the
    relevant population with a bachelor's degree or higher, subject to
    the definition in the source dataset.

Percentages should be stored consistently. For example, a proportion of
`0.089` represents `8.9%` when formatted as a percentage. Avoid
multiplying by 100 and then applying percentage formatting, which would
produce an inflated result.

### 5. Analysis

County-level values were compared to identify geographic differences and
explore whether educational attainment varied alongside poverty and
unemployment.

The analysis is observational. County-level patterns should be described
as associations rather than causal effects. County averages also cannot
be used to infer the circumstances of every individual living in those
counties.

## Dashboard and Visualizations

Microsoft Power BI was used to present the analysis through county
comparisons, charts, and geographic mapping.

The dashboard is intended to help readers:

-   Compare educational attainment across counties.
-   Examine differences in poverty and unemployment.
-   Explore geographic patterns across Massachusetts.
-   Consider how the measures vary in relation to one another.

## Limitations

-   The datasets may use different reporting periods, population
    definitions, and estimation methods.
-   County-level data can conceal substantial differences within
    counties.
-   Measures from different sources may not be directly comparable
    without checking their definitions.
-   Correlation does not establish causation.
-   The analysis may be affected by missing data, revisions, or
    differences in source methodology.

## Reproducibility

To reproduce the project:

1.  Obtain the original datasets listed in `data_sources.md`.
2.  Apply the documented cleaning and standardization steps.
3.  Match records using consistent county identifiers.
4.  Recalculate or verify the measures used in the dashboard.
5.  Open the Power BI project file and refresh the data connections as
    needed.

## Tools

-   **Microsoft Excel:** Data review, cleaning, and preparation.
-   **Microsoft Power BI:** Data integration, analysis, and
    visualization.
-   **GitHub:** Project versioning and documentation.

## Further Documentation

See `data_sources.md` for dataset-level source information and
citations. Replace all bracketed or provisional details in that document
with verified information before treating the project as fully
documented.
