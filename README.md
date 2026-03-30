# 👻 Spectres of Disinvestment

## Overview
**Spectres of Disinvestment** explores and predicts the early-onset of gentrification based on intentional, systematic disinvestment and policing within the public and private sectors in New York City.

This project examines the asymmetrical and deleterious effects of gentrification across the greater city by analyzing socioeconomic features such as housing quality, policing, median rent, evictions, vacant properties, and building permits over several years.

## Analytical Framework
How do we measure/indicate gentrification, displacement, and their causes?
- **Housing & Displacement:** Median rent increases vis-a-vis income, evictions, foreclosure rates, building permits (new construction, upgrades), and rent burden.
- **Disinvestment Indicators:** Housing quality complaints (e.g., 311 Service Requests), housing complaint resolution processes, vacant/abandoned properties, and public/capital expenditures.
- **(Over)policing Indicators:** Non-violent vs. Violent crime arrests, stop & frisks, and civilian complaints.

### Geographical Scope
The exploratory data analysis uses zip code-level grouping for mapping city-wide trends and highlighting specific neighborhood archetypes:
- **Control (Gentrified):** Williamsburg
- **Target (Undergoing Gentrification):** Harlem
- **Target (Underinvestment/Not Gentrifying):** Brownsville

## Project Structure
- `Colabs/`: Jupyter Notebooks documenting the data pipeline from Aggregation and EDA to Machine Learning modeling, including:
  - 311 Complaints Data Cleaning, Aggregation, & EDA
  - Evictions Data Cleaning, Aggregation, & EDA
  - Median Rent and Permits EDA & Mapping
  - Feature Engineering & Merging
  - Regression Model Analysis
- `Datasets/`: Directory containing raw, intermediate, and finalized datasets used throughout the project (e.g., 311 Service Requests, Evictions 2017-2021, Market Rent, NYPD Arrests, Vacant Properties, etc.). Includes geographic boundary data and code dictionaries.
  - Subfolders included: `Zip Code Census Data`, `Geo Data`, and grouped sets for `Aggregated Datasets (By Zip Code and Year)`.

## Datasets utilized
- **Open Data NYC:** Housing Code Complaints (311 Service Requests)
- **Open Data NYC:** NYPD Arrests Data (Historic)
- **Civilian Complaint Review Board (CCRB):** [Data Transparency Initiative](https://www1.nyc.gov/site/ccrb/policy/data-transparency-initiative.page)
- **Zillow:** Market Rent Data

## Key Findings
Our geospatial analysis exposed emergent patterns of early onset gentrification and a surging correlation between increasing median rents and rising disinvestment complaints. High eviction rates and housing quality complaints heavily impacted communities across the city (e.g., South Bronx, Eastern Queens) while highlighting a shifting urban dynamic in core neighborhoods like Northern Brooklyn and Uptown Manhattan (Harlem). 

While limits on accessible data restricted the explanation of variance in rates of change to the median rent for the city as a whole, the regression modeling encapsulates the building blocks for further fine-tuning model predictive capabilities through the possibility of developing classification topologies that can help determine communities vulnerable to gentrification.
