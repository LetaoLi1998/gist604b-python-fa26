
# Python for GIS

**Student:** Letao Li  
**Course:** GIST 604B - Open Source GIS  
**Module:** Module 3 - Python for GIS  
**University of Arizona**

## Project Description

This project explores the use of Python for working with tabular, vector, and raster GIS data. It includes Jupyter notebooks and Python scripts for data processing, spatial analysis, and visualization using pandas, GeoPandas, and Rasterio.

## Tools and Technologies

- Python
- pandas
- GeoPandas
- Rasterio
- Jupyter Notebook
- GitHub Codespaces

## What I Did

- Worked with tabular data using pandas.
- Processed vector spatial data using GeoPandas.
- Explored raster data processing using Rasterio.
- Performed spatial overlay and visualization in Jupyter notebooks.
- Worked with Python scripts for GIS data processing.

## How to View / Run

1. Open this repository using GitHub Codespaces or clone it to a local computer.
2. Set up the Python environment using the provided configuration files.
3. Open the Jupyter notebooks in the `notebooks/` directory.
4. Run the notebook cells to explore the workflows and results.
5. Refer to the `src/` directory for Python scripts and the `tests/` directory for unit tests.

## Repository Structure

    .
    ├── README.md
    ├── .devcontainer/
    │   ├── devcontainer.json
    │   └── Dockerfile
    ├── data/
    │   ├── neighborhood_samples.geojson
    │   ├── temperature_readings.csv
    │   └── weather_stations.csv
    ├── notebooks/
    │   ├── pandas/
    │   ├── geopandas/
    │   └── rasterio/
    ├── src/
    │   ├── pandas_basics.py
    │   ├── geopandas_basics.py
    │   └── download_real_data.py
    ├── tests/
    │   ├── test_pandas_basics.py
    │   └── test_geopandas_basics.py
    ├── .gitignore
    ├── pyproject.toml
    └── uv.lock

## Notes

- Notebooks are for exploration and learning.
- Final implementations are in `src/`.
- Tests validate pandas and GeoPandas functionality.
- Rasterio work is completed entirely in the notebook.
