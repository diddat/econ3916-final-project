# Rent Prediction App

Predicting the median gross rent of U.S. places (cities, towns and census-designated places) from their housing and demographic characteristics, using American Community Survey 2020–2024 5-Year Estimates.

## Question
How well can we predict a U.S. place's median gross rent from its median household income, rental vacancy rate, renter share, median year built and population, and is that good enough for a city housing or planning department to act on?

This is a prediction question, not a causal one: the goal is to forecast rent for places the model has not seen, not to estimate what would happen to rent if any one characteristic changed.

## Data
U.S. Census Bureau, American Community Survey **2020–2024 5-Year Estimates**, place level, all 50 states and DC (32,038 places), pulled from the Census API (`https://api.census.gov/data/2024/acs/acs5`) on 2026-12-09.

| Table | Variable |
|---|---|
| B25064 | Median gross rent (target) and its margin of error |
| B19013 | Median household income |
| B25003 | Occupied and renter-occupied housing units |
| B25004 | Vacant units for rent; rented, not occupied |
| B25035 | Median year structure built |
| B01003 | Total population |

The 5-year file is used because it is the only ACS product that covers small places. (The 2021–2025 5-year estimates are not released until January 2027.)

The data are saved in `data/acs_places_2020_2024.csv`. To rebuild them from scratch, delete that file, add a free [Census API key](https://api.census.gov/data/key_signup.html) as a Colab secret (or environment variable) named `CENSUS_API_KEY`, and run the notebook.

## Repository
| Path | What it is |
|---|---|
| `econ3916_final_project.ipynb` | The full project notebook: question, data, EDA, models |
| `data/acs_places_2020_2024.csv` | The raw Census pull the notebook loads |

## Reproduce
Open `econ3916_final_project.ipynb` in Google Colab and choose **Runtime → Run all**. The notebook reads the data from this repository, so no setup is needed.

## Models
- Linear regression with Ridge regularisation (baseline)
- Random forest regressor

## Status
- Milestone 1 (proposal): done
- Milestone 2 (EDA): done, Part 2 of the notebook
- Milestone 3 (modeling): in progress
