# Los Angeles Urban Heat Analysis

[insert photo]

photo caption:

## About
This repository contains a notebook `la-urban-heat.ipynb` visualizing ...

## Repository Structure

```
la-urban-heat-analysis
├── .gitignore
    ├── images
    └── data
├── la-urban-heat.ipynb
└── README.md
```

## Data access
**Landsat Collection 2 Level-2 surface temperature**
The `landsat-c2-l2` collection was downloaded from the [Microsoft Planetary Computer STAC catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) and used locally.

Data files:
* `[INSERT]`

**Los Angeles urban area**
The urban area polygons were downloaded from the [Census Bureau’s 2026 TIGER/Line shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341) and used locally. 

Data files:
* `[INSERT]`

**LA28 facilities**
The CSV file with the 19 permanent, on-land LA28 competition facilities in the Los Angeles area (and their approximate coordinates) was downloaded [here](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP?usp=sharing) and used locally. The list comes from the [official LA28 venue list](https://la28.org/en/games-plan/venues.html), cross-referenced with [venue status on Wikipedia](https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics), and compiled by the EDS 220 teaching team. 

Data files:
* `la28-facilities.csv`

## Authors
[Courtney Lorey](https://github.com/cllorey/cll214final), Bren School of Environmental Science & Management, University of California, Santa Barbara

This code and data is based on exercises from [Carmen Galaz-Garcia](https://github.com/carmengg) for [EDS 220: Working with Environmental Datasets](https://meds-eds-220.github.io/MEDS-eds-220-course/).

## References

U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Nov. 24, 2026]

U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: Nov. 24, 2026]

LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Nov. 24, 2026]

Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics. [Accessed: Nov. 24, 2026]
