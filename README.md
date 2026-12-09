# Charging Behind the Curve: Electric Vehicle Adoption and Public Charging Supply in Washington State (2017–2025)

**Interactive notebook:** https://sravyasss.github.io/Washington-State-EV-Analysis/

The page above is the rendered version of the complete notebook (`Code/03_ev_adoption_complete_notebook.ipynb`), which covers EDA, cleaning, merging and all final visualizations.


## Project Overview

Registered passenger EVs in Washington grew from 28,485 in December 2017 to 266,805 in December 2025. Drivers who cannot charge at home depend on public charging, so we asked whether the public network has kept pace with this growth and whether the gaps fall more heavily on lower-income or rural counties. This project combines county-level data on EV registrations, public charging ports, population, income and rural-urban classification for all 39 Washington counties, and answers three questions with interactive Altair visualizations:

1. Has public charging kept pace with EV growth statewide since 2017?
2. Which counties have the biggest charging gaps?
3. How are income and rurality in a county related to charging supply per EV?

The main finding is that public charging has not kept pace with EV growth. The largest gaps are in some high-adoption counties, while lower-income and rural counties have more ports per EV, mostly because they have few EVs.

## Data

All data are public. The original datasets are in `data/01_raw_data.zip`, and the cleaned and merged files used by the final visualization notebook are in `data/02_cleaned_merged_data.zip`.

- **WA Department of Licensing, EV Population Size History by County.** Monthly EV registrations by county, split into battery EVs and plug-in hybrids. https://data.wa.gov/d/3d5d-sdqb
- **U.S. Department of Energy, Alternative Fuels Data Center, charging stations.** Public Level 2 and DC fast charging ports, using December 31 snapshots from 2017 to 2025. https://afdc.energy.gov/data_download
- **U.S. Census Bureau, median household income (ACS B19013).** 2020 to 2024 5-year estimates. https://data.census.gov/table/ACSDT5Y2024.B19013
- **U.S. Census Bureau, county population estimates.** 2017 to 2019 comes from the intercensal county file (CC-EST2020INT-ALLDATA), and 2020 to 2025 comes from the Census population estimates datasets.
  - 2010 to 2020 intercensal: https://www.census.gov/data/tables/time-series/demo/popest/intercensal-2010-2020-counties-detail.html
  - 2020 to 2025: https://www2.census.gov/programs-surveys/popest/datasets/
  - File layout for the year codes: https://www2.census.gov/programs-surveys/popest/technical-documentation/file-layouts/2010-2020/intercensal/county/CC-EST2020INT-ALLDATA.pdf
- **U.S. Census Bureau, Washington county boundaries (Cartographic Boundary File).** Used for the maps and to place each charging station in a county. https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html
- **USDA, Rural-Urban Continuum Codes (2023).** Sorts counties into metro (codes 1 to 3) and nonmetro (codes 4 to 9). https://www.ers.usda.gov/data-products/rural-urban-continuum-codes
- **Washington State Department of Transportation, 2021 State Highway National Highway System routes.** Used to mark which counties have an interstate (I-5, I-82, I-90 or I-182). https://wsdot.wa.gov/sites/default/files/2022-09/2021_Washington_State_Hwy_NHS_List.pdf

## Notebooks

The notebooks are numbered in the order they were developed.

| Notebook | What it contains |
|---|---|
| `Code/01_hw8_eda_and_merging.ipynb` | Exploratory data analysis, cleaning and merging of the raw data sources into one county-year panel. |
| `Code/02_ev_adoption_final_visualizations.ipynb` | Clean code only: loads the cleaned and merged data and builds the final analysis and visualizations. |
| `Code/03_ev_adoption_complete_notebook.ipynb` | The complete notebook, combining notebooks 01 and 02 (EDA, cleaning, merging and final visualizations) in one place. It is the source of `index.html`. |

## Analysis

**Cleaning and merging (notebook 01, also included in notebook 03)**
- Kept the December 31 value of each year for both EV registrations and charging stations, so the two series describe the same point in time.
- Kept passenger vehicles only, and dropped 117 EV records with no county.
- Kept public stations only, and defined total ports as Level 2 plus DC fast ports.
- Assigned each station to a county with a spatial join against the Census county boundaries. Nine shoreline stations were assigned to the nearest county, and three stations with clearly incorrect coordinates were removed.
- Used one 2020 to 2024 income estimate per county for every year and divided the counties into four income groups that stay fixed across years.
- Classified counties with codes 1 to 3 as metro (19 counties) and codes 4 to 9 as nonmetro (20 counties).
- Marked each county as on an interstate or not using the WSDOT route data.

**Final analysis and visualizations (notebook 02, also included in notebook 03)**
- Step 1: Merged all sources by county FIPS code and year into a panel of 351 rows (39 counties, 9 years), and checked for duplicates, missing values and that battery EVs plus plug-in hybrids equal total EVs.
- Created two rates: public ports per 1,000 registered EVs (charging supply) and EVs per 1,000 residents (adoption). Statewide and group rates are calculated from combined totals, and counties with fewer than 500 EVs in 2025 are flagged because their ratios can change sharply.
- Step 2: Three exploratory plots to check the basic properties of the data.
- Step 3: Twelve final plots in three parts, Goals 1 to 4 (is charging keeping pace?), Goals 5 to 8 (where are the gaps?) and Goals 9 to 12 (who is left behind?). Each goal has a final plot and a description of the design choices.
- Step 4: A dashboard that brings one plot from each part together.
- Step 5: Findings and limitations.
- Every final chart has tooltips and alt text. Each color means one thing: green for EVs, purple for public charging ports, and blue and orange for metro and nonmetro counties.

**How to run the notebooks**
1. To just view the results, open the rendered page: https://sravyasss.github.io/Washington-State-EV-Analysis/
2. To run everything from the raw data through the final charts, open `Code/03_ev_adoption_complete_notebook.ipynb` in Google Colab or Jupyter.
3. To run only the final visualizations on the already cleaned data, open `Code/02_ev_adoption_final_visualizations.ipynb`. To see only the cleaning and merging, open `Code/01_hw8_eda_and_merging.ipynb`.
4. Install pandas, numpy and altair (version 5 or later) if needed. Notebooks 01 and 03 also use the geospatial libraries imported in their first cells for the county spatial join.
5. Run all cells. The notebooks load the data files from this repository (the `data/` folder), so they need an internet connection.

**Repository Structure**
```
Washington-State-EV-Analysis/
│
├── Code/
│   ├── 01_hw8_eda_and_merging.ipynb
│   ├── 02_ev_adoption_final_visualizations.ipynb
│   └── 03_ev_adoption_complete_notebook.ipynb
│
├── data/
│   ├── 01_raw_data.zip
│   └── 02_cleaned_merged_data.zip
│ 
├── report/
│   └── Final project Report-DATA 5310.pdf
│
├── Final_Presentation.pdf
│
├── index.html
├── README.md
└── LICENSE
```


## Results

- EVs grew 9.4 times between 2017 and 2025, while public charging ports grew 4.6 times, so public ports per 1,000 EVs fell from about 60 to 29.
- Level 2 charging, about three-quarters of public ports, fell behind (19 to 46 EVs per port). DC fast charging roughly kept pace (152 to 136 EVs per port).
- Battery EVs rose from 66% to 79% of registered EVs, which makes the charging gap more consequential.
- EV adoption is highest around Puget Sound and the islands. Island, Snohomish and King have above-average adoption but below-average ports per EV, and Garfield has no public ports.
- Lower-income counties have more ports per EV, not fewer: about 96 per 1,000 EVs in the lowest-income group and 25 in the highest. The highest-income counties hold 87% of the state's EVs, so their ports are shared by more vehicles. The gap between income groups narrowed after 2017.
- Rural counties also have more ports per EV, but per resident every rural-urban code has about 7 to 12 ports per 10,000 residents, so the difference comes from having few EVs, not more chargers.
- Rural fast charging is concentrated in counties on interstates, about 52 fast ports per 1,000 EVs compared with about 11 in nonmetro counties without an interstate.
- Limitations: the ratios compare ports with registrations, so they do not show how busy chargers are or how far drivers travel. The data cover public charging only, and all results are associations, not causes.

## Authors

Anushka Maddisetty, Hamda Hassan, Hemant Arulijothi, Sandeep Mukkala and Sravya Murala


## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Acknowledgments

- Dr. Ariana Mendible and the DATA 5310 course materials for the visualization principles used in the project.
- The Altair library (VanderPlas et al., 2018) for building the interactive visualizations.
- The Washington State Department of Licensing, U.S. Department of Energy, U.S. Census Bureau, USDA Economic Research Service and Washington State Department of Transportation for providing the public data.
