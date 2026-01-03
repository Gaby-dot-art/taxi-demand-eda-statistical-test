# Chicago Taxi: EDA + Hypothesis Testing (Loop → O’Hare, Rain vs No Rain)

## Project Overview
This project analyzes Chicago taxi trip data to identify demand patterns and test whether weather affects trip duration.
The work is split into two stages:
1) Exploratory Data Analysis (EDA) on trip demand and company performance
2) Hypothesis testing on trip duration from **Loop** to **O'Hare** on Saturdays, comparing **rainy vs non-rainy** days

## Data
The dataset includes taxi trips with attributes such as pickup/dropoff areas, trip counts, company information, and trip duration.
Weather conditions were used to label Saturdays as rainy or non-rainy for the hypothesis test.

## Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib (and/or Seaborn)
- SciPy (statistical testing)
- Jupyter Notebook

## Stage 1 — EDA Highlights
- In **November 2017**, the **Loop** neighborhood led the average number of trips with **10,727 rides**, standing out as the main passenger destination.
- Among taxi companies, **Flash Cab** showed the highest demand and market positioning, with **USD 19,558** in rides, clearly outperforming **Taxi Affiliation Services** (**USD 11,442**).
- This behavior may be partially influenced by major seasonal events in November (e.g., **Black Friday** and **Thanksgiving**), which can significantly increase city mobility.

## Stage 2 — Hypothesis Testing
### Research question
Does rain affect the average trip duration from **Loop** to **O'Hare** on Saturdays?

### Hypotheses
- **H0 (null):** The mean trip duration on rainy Saturdays is equal to that on non-rainy Saturdays.
- **H1 (alternative):** The mean trip duration on rainy Saturdays is different from that on non-rainy Saturdays.

### Method
A statistical test was applied to compare the two groups (rainy vs non-rainy Saturdays), using a standard significance level (alpha).

## Conclusions
The project combines descriptive insights (demand and company performance) with statistical inference to support evidence-based decision-making.
Results can be useful for operational planning, forecasting, and improving customer experience under different weather conditions.

## Repository Structure
├── 01_chicago_taxi_eda_hypothesis_testing.ipynb
└── README.md
