# NYC Sanitation Fines and Small Residential Properties

## Project Overview

This project examines the distribution of New York City Department of Sanitation (DSNY) violations and outstanding sanitation debt among small residential properties. Using sanitation violation records, property data, and neighborhood-level demographic information, the analysis explores which properties are affected by outstanding fines and whether neighborhood characteristics are associated with the likelihood of having unpaid sanitation debt.

The project focuses on small residential properties, with particular attention to properties with one to three residential units.

## Research Questions

- How widespread is outstanding sanitation debt among small residential properties in New York City?
- Are certain neighborhoods disproportionately affected?
- Is there an association between neighborhood income and the likelihood that a property has outstanding sanitation debt?

## Key Findings

- Property size matters: Three-unit residential properties were substantially more likely to have outstanding sanitation debt than one-unit properties.

- Neighborhood poverty: Properties in census tracts with higher poverty rates were more likely to have outstanding sanitation debt. This positive relationship remained statistically significant across multiple regression models.

- Neighborhood income: Median household income was negatively associated with outstanding sanitation debt. Properties in higher-income census tracts were less likely to have outstanding debt, controlling for poverty rates.

- Racial composition: A higher percentage of Black residents in a census tract was positively associated with both the amount of outstanding debt and the likelihood that a property had outstanding debt.

- Property size: Properties with more residential units were more likely to have outstanding sanitation debt. Three-unit properties showed a stronger association with debt than smaller properties.

## Data Sources

- NYC Department of Sanitation (DSNY) / Office of Administrative Trials and Hearings (OATH):
  - Sanitation violation records containing violation details, penalty amounts, and outstanding balances.
- NYC Department of City Planning:
  - PLUTO property data containing building characteristics and residential unit counts.
- U.S. Census Bureau:
  - American Community Survey (ACS) data containing neighborhood-level demographic and socioeconomic characteristics, including income, poverty, and racial and ethnic composition.
  
## Methodology

Methodology

Part 1: Data Cleaning and Preparation
- Cleaned and processed DSNY OATH sanitation violation records.
- Identified properties with outstanding sanitation debt based on imposed penalties and remaining balances.
- Matched violation records to PLUTO property data.
- Restricted the analysis to small residential properties with one to three residential units.

Part 2: Geographic and Demographic Analysis
- Examined the geographic distribution of properties with outstanding sanitation debt.
- Integrated ACS demographic and socioeconomic data.
- Explored relationships between neighborhood characteristics and outstanding sanitation debt.

Part 3: Statistical Analysis
- Used ordinary least squares (OLS) regression to examine associations between neighborhood characteristics and outstanding debt.
- Used logistic regression to examine whether neighborhood characteristics were associated with the likelihood that a property had outstanding debt.

## Statistical Analysis

The project uses descriptive statistics and regression models to examine patterns in outstanding sanitation debt.

- Ordinary least squares (OLS) regression was used to examine associations between neighborhood characteristics and outstanding debt.
- Logistic regression was used to examine whether neighborhood characteristics were associated with the likelihood that a property had outstanding debt.


## Limitations

The analysis identifies statistical associations, not causal relationships. Neighborhood-level demographic characteristics do not necessarily reflect the circumstances of individual property owners. The findings are also dependent on the completeness and accuracy of the underlying administrative records.
