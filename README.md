# Module 3 – Python for GIS

**Student:** Courtney Campbell  
**Course:** GIST 604B – Open Source GIS  
**Module:** 3 – Python for GIS  
**University of Arizona**

## Project Description

This repository demonstrates geospatial programming and spatial data analysis using Python and open-source GIS libraries. The project focuses on processing tabular, vector, and raster datasets through reproducible Python workflows, Jupyter Notebooks, and automated testing.

## Tools and Technologies

- Python
- Pandas
- GeoPandas
- Rasterio
- Jupyter Notebook
- Pytest
- Docker
- GitHub Codespaces
- Visual Studio Code
- Git and GitHub
- uv Python Package Manager

## What I Did

- Processed and analyzed tabular datasets using Pandas.
- Manipulated vector geospatial data and performed spatial operations using GeoPandas.
- Processed, analyzed, and visualized raster datasets using Rasterio.
- Implemented reusable Python functions and used automated tests to validate functionality.
- Developed reproducible geospatial workflows using Jupyter Notebooks and GitHub Codespaces.

## How to View / Run

### View the Notebooks

Navigate to the `notebooks/` directory to explore the completed Pandas, GeoPandas, and Rasterio exercises directly on GitHub.

### Run the Project

1. Clone the repository or open it using GitHub Codespaces.
2. Install the required dependencies:

   ```bash
   uv sync
   ```

3. Open the Jupyter Notebooks in Visual Studio Code.
4. Select the appropriate Python environment.
5. Run the notebook cells in sequence.

### Run Automated Tests

Execute the following command from the repository root:

```bash
uv run pytest -v
```

## Repository Structure

| Folder or File | Description |
|---|---|
| `.devcontainer/` | Development container and Docker configuration |
| `data/` | Tabular and geospatial datasets |
| `notebooks/pandas/` | Tabular data processing exercises |
| `notebooks/geopandas/` | Vector geospatial analysis exercises |
| `notebooks/rasterio/` | Raster processing and analysis exercises |
| `src/` | Python functions and data acquisition scripts |
| `tests/` | Automated Pandas and GeoPandas tests |
| `.gitignore` | Git file exclusion configuration |
| `pyproject.toml` | Python project configuration and dependencies |
| `uv.lock` | Dependency lock file |
| `README.md` | Project documentation |

## Acknowledgments

This project was completed as part of GIST 604B – Open Source GIS at the University of Arizona using the course-provided starter repository.
