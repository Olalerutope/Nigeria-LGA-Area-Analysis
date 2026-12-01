# Nigeria Administrative Boundaries & LGA Area Analysis

This repository contains a Python geospatial analysis notebook (`Nigeria_explore.ipynb`) exploring Nigeria's administrative boundaries (country, state, and Local Government Area levels) and calculating land area across LGAs.

## Overview
- **Boundary Mapping:** Loads and visualizes Nigeria national, state, and LGA shapefiles using GeoPandas and Matplotlib.
- **Area Calculation:** Computes polygon areas in square kilometers ($\text{km}^2$) from a projected Coordinate Reference System (CRS).
- **Data Cleaning & Aggregation:** Groups multi-polygon LGAs by State and LGA name, standardizes text formatting, and ranks LGAs by size.
- **Visualization:** Plots a bar chart of the top 20 largest Local Government Areas in Nigeria.

## Tools Used
- **Python** (`pandas`, `geopandas`, `matplotlib`)
- **Google Colab**

## How to Run
1. Click the **Open in Colab** badge at the top of `Nigeria_explore.ipynb`.
2. Update the shapefile file paths to point to your local or Google Drive directory containing Nigeria's administrative boundary shapefiles.
3. Run all cells sequentially.
