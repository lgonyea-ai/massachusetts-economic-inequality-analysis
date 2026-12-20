# Massachusetts Economic Inequality Analysis

## Project Overview

This independent data analysis project examines the relationship between poverty, unemployment, and higher education attainment across all 14 counties in Massachusetts.

Using publicly available government datasets, the project explores geographic and socioeconomic differences across the state and investigates how educational attainment relates to economic outcomes.

The project uses Microsoft Excel for data preparation and Microsoft Power BI for data visualization and dashboard development.

## Research Questions

1. How does bachelor's degree attainment vary across Massachusetts counties?
2. Is higher educational attainment associated with lower poverty rates?
3. How does unemployment vary across Massachusetts counties, and how does it relate to educational attainment and poverty?

## Dashboard

The Power BI dashboard combines county-level data to provide a comparative overview of socioeconomic conditions across Massachusetts.

![Massachusetts Economic Inequality Dashboard](dashboard/dashboard_screenshot.png)

The dashboard includes:

- County-level bachelor's degree attainment comparisons.
- Poverty rate comparisons across Massachusetts counties.
- Unemployment rate comparisons.
- Geographic visualization of county-level educational attainment.
- Comparative analysis of poverty, unemployment, and educational attainment.

## Key Findings

### Higher Education Attainment

- Bachelor's degree attainment ranged from 28.93% in Hampden County to 58.99% in Middlesex County.
- Middlesex County recorded the highest bachelor's degree attainment.
- Hampden County recorded the lowest bachelor's degree attainment.

### Poverty

- County poverty rates ranged from 6.50% to 17.60%.
- Higher educational attainment generally coincided with lower poverty rates across the counties analyzed.

### Unemployment

- County unemployment rates ranged from 2.90% to 5.80%.
- Unemployment rates varied across counties, although the observed range was narrower than the differences in educational attainment and poverty.

Overall, the findings suggest an inverse relationship between educational attainment and poverty across Massachusetts counties. These observations demonstrate correlation rather than causation.

## Data Sources

The project uses publicly available government datasets compiled by the U.S. Department of Agriculture's Economic Research Service (USDA ERS).

### Poverty Data

**Source:** U.S. Census Bureau, Small Area Income and Poverty Estimates (SAIPE).

- Data year: 2023
- Geographic level: County
- Primary measure: Percentage of the population living in poverty.

### Unemployment Data

**Source:** U.S. Bureau of Labor Statistics, Local Area Unemployment Statistics (LAUS).

- Data year: 2023
- Geographic level: County
- Primary measure: Unemployment rate.

### Educational Attainment Data

**Source:** U.S. Census Bureau, American Community Survey (ACS), five-year estimates.

- Data period: 2019–2023
- Geographic level: County
- Primary measure: Percentage of the population with a bachelor's degree or higher.

### Data Repository

U.S. Department of Agriculture, Economic Research Service. (n.d.). *County-level data sets.*

https://www.ers.usda.gov/data-products/county-level-data-sets

## Methodology

### 1. Data Collection

Collected publicly available county-level datasets covering poverty, unemployment, and educational attainment in Massachusetts.

### 2. Data Cleaning

Prepared the datasets for analysis by reviewing geographic identifiers, checking for missing values and duplicates, and standardizing county-level information.

### 3. Data Integration

Combined the datasets using standardized county identifiers to create a unified dataset containing poverty, unemployment, and educational attainment measures for all 14 Massachusetts counties.

### 4. Data Analysis

Compared county-level socioeconomic indicators to identify geographic differences and examine potential relationships between educational attainment, poverty, and unemployment.

### 5. Data Visualization

Developed a Power BI dashboard incorporating comparative charts and geographic mapping to communicate the findings.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, organization, and preparation |
| Microsoft Power BI | Data visualization and dashboard development |
| GitHub | Project documentation and portfolio presentation |
| USDA ERS | Government data repository |
| U.S. Census Bureau | Poverty and educational attainment data |
| U.S. Bureau of Labor Statistics | Unemployment data |

## Project Limitations

Several limitations should be considered when interpreting the findings:

- The datasets cover different measurement periods, with poverty and unemployment measured in 2023 and educational attainment covering 2019–2023.
- County-level analysis does not capture differences between individuals or neighborhoods within counties.
- An observed relationship between educational attainment and poverty does not establish causation.
- Other economic and demographic factors, including household income, industry composition, and cost of living, may influence the observed differences.

## Project Structure

```text
massachusetts-economic-inequality-analysis/
│
├── README.md
│
├── Data/
│   ├── poverty_data.xlsx
│   ├── unemployment_data.xlsx
│   ├── education_data.xlsx
│   └── cleaned_massachusetts_data.xlsx
│
├── Dashboard/
│   ├── massachusetts_dashboard.pbix
│   ├── dashboard.pdf
│   └── dashboard_screenshot.png
│
├── Visualizations/
│
└── Documentation/
    ├── data_sources.md
    └── methodology.md
```

## Conclusion

This project demonstrates how publicly available government data can be used to examine socioeconomic differences across Massachusetts.

By integrating poverty, unemployment, and educational attainment data, the analysis provides a geographic perspective on economic inequality and highlights the relationship between educational opportunities and economic outcomes.

The project also demonstrates practical experience in data preparation, quantitative analysis, and data visualization using Microsoft Excel and Power BI.
