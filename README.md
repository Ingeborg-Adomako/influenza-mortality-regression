# Influenza Mortality by Age, Sex and Census Region, U.S. Adults 2018–2024

Hierarchical multiple linear regression · SPSS

## Question

How well do age, sex and census region predict influenza mortality rates among U.S. adults, and does each predictor add anything once the others are in the model?

## Key findings

- **Age alone explained 63% of the variation** in influenza mortality rates (R² = 0.633) and was by far the strongest predictor (standardized β = 0.796).
- Adding sex raised R² by only 0.004. Male sex was a statistically significant but small predictor (standardized β = 0.060).
- Adding census region added nothing measurable (ΔR² = 0.002, p = 0.331).
- Final model: R² = 0.639, F(5, 530) = 187.6, p < 0.001.

## Data

[CDC WONDER](https://wonder.cdc.gov/) underlying cause of death files, 2018–2024, influenza deaths (ICD-10 J09–J11), 
grouped by single year of age, sex, and census region (Northeast, Midwest, South, West). The data are public.

- Outcome: influenza deaths per 100,000 population, calculated for each age–sex–region group.
- Ages 19–84. Ages under 18 were excluded because death counts were too low, and ages 85+ because CDC WONDER suppresses their population counts at this level of detail.
- Cells with suppressed counts (1–9 deaths) were excluded, leaving 536 age–sex–region groups.

## Methods

| Step | What we did |
|---|---|
| Descriptives | Distribution by sex, region and age; matrix scatterplot of predictors and outcome |
| Model building | Predictors entered in blocks: Model 1 age; Model 2 + sex; Model 3 + census region |
| Model comparison | R² change and F-change tests at each step |
| Diagnostics | Residual distribution, heteroscedasticity, influential observations |

## Results

| Model | Predictors | R² | ΔR² | p (F change) |
|---|---|---|---|---|
| 1 | Age | 0.633 | 0.633 | < 0.001 |
| 2 | Age, sex | 0.637 | 0.004 | 0.021 |
| 3 | Age, sex, census region | 0.639 | 0.002 | 0.331 |

The residuals showed heteroscedasticity, which is a limitation of a linear model for rate data. A count model with a population offset (Poisson or negative binomial) would be the natural next step.

Full paper: [Influenza_mortality_age_sex_region.pdf](paper/Influenza_mortality_age_sex_region.pdf)

## Tools

SPSS (version 31), CDC WONDER

## My role

This was a group project for Advanced Applied Linear Modeling class. 
My roles were:
- Putting together the results section based on analysis findings.
- Writing the discussion, comparing our results to current literature and stating the limitations and next steps.
