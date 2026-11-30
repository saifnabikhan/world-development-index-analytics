# World Development Index Analytics Platform
**Tools:** Databricks · PySpark · Spark SQL · Python · Bokeh · Matplotlib · Seaborn · ipywidgets

## Project Overview
Built an end-to-end data analytics platform on Databricks to analyze World Bank 
World Development Index (WDI) data spanning 200+ countries and 1,400+ indicators 
from 2000 to present. Designed for policy analysts to explore global economic and 
social development trends interactively.

## Architecture
Implemented a **Bronze-Silver-Gold medallion architecture** on Databricks:
- **Bronze** — Raw ingestion of World Bank WDI CSV files
- **Silver** — Cleaned, validated, and standardized data
- **Gold** — Aggregated, analysis-ready tables powering the dashboard

## Analysis Areas
- Global life expectancy trends by country and year
- GDP per capita distribution across nations
- Top 10 countries by average life expectancy since 2000
- Correlation between government education expenditure and adult literacy rates
- Unemployment vs. female labor force participation heatmap
- Interactive country and indicator explorer with dynamic filtering

## Key Insights
- Strong positive correlation found between education expenditure (% of GDP) 
  and adult literacy rates across 150+ nations
- Top 20 countries by unemployment rate show significant variance in female 
  labor force participation, suggesting structural differences beyond economic cycles
- Global average life expectancy shows consistent upward trend from 2000 to present 
  with notable dips correlating to known global health events

## Dashboard Features
- **Choropleth world maps** — life expectancy and population by country
- **Interactive trend lines** — any country, any indicator, any time range
- **Heatmaps** — unemployment and labor force participation by country
- **Scatter plots** — education spending vs. literacy rate correlations
- **Dynamic widgets** — dropdown selectors for country and indicator built with ipywidgets

## Technologies Used
| Technology | Purpose |
|------------|---------|
| Databricks | Cloud data platform and notebook environment |
| PySpark | Distributed data processing and transformation |
| Spark SQL | Complex aggregations and time-series queries |
| Bokeh | Interactive visualizations and choropleth maps |
| Matplotlib / Seaborn | Statistical charts and heatmaps |
| ipywidgets | Interactive dashboard controls |
| pandas | Local data manipulation and plotting prep |

## Files
| File | Description |
|------|-------------|
| `wdi_analysis.ipynb` | Full Databricks notebook with pipeline and visualizations |


## Limitations and next steps

- The World Bank file includes regional groups (e.g. "World", "Euro area")
  alongside countries; some averages include them. Next step: filter to
  countries only using the Region column in WDICountry.
- All data comes from World Bank files (WDIData, WDICountry, WDISeries and
  notes files) - multiple files, one source.
- The education-spending vs literacy chart shows correlation, not causation.
