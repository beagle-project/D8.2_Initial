# BEAGLE | Article 17 reporting coverage, 2013–2018  gap examples

Scripts for GBI example - case study gaps (differences between tabular and spatial data of Article 17 data) for the milestone.
These scripts are functional but will be completely reworked later on.
The main point is to highlight the issues that exist with the article 17 data as a source along with some examples of data gaps for D8.2

## Run locally

1. Open this folder as the working directory in a Jupyter-compatible editor. Select a Python environment with the packages in [requirements.txt](requirements.txt). To install them in the active environment, run `python -m pip install -r requirements.txt`.
2. For notebook 1, install the Microsoft Access ODBC driver matching your Python architecture. The Python package `pyodbc` uses that driver to open the database.
3. Check that the two inputs below exist. Start each notebook with a fresh kernel and run its cells from top to bottom. (They can be downloaded at: https://www.eea.europa.eu/en/datahub/datahubitem-view/d8b47719-9213-485a-845b-db1bfe93598d )

- `Data/Article17_2020_dataset_mdb/Article17_2020_dataset_20201013.accdb`
- `Data/art17_2013_2018_public.gdb/`

The files need to be inside a "Data" folder in the main directory.

## Workflow

Run [1. Prepare and compare records](Milestone_Beagle_1.ipynb) first. Its last cell overwrites these files in `Data/outputs/main_dataframes/`.

| Files | Contents                                  |
| --- |-------------------------------------------|
| `spatialDF_species.csv`, `spatialDF_habitats.csv` | Spatial records with WKT geometry         |
| `nonspatialDF_species.csv`, `nonspatialDF_habitats.csv` | Tabular records exported without geometry |
| `species_comparison.csv`, `comparison_summary.csv` | Species comparison and summary tables     |

The remaining notebooks can run independently once the CSVs exist.

- [2. Explore grassland butterflies](Milestone_Beagle_2.ipynb) reads the first four CSVs and displays comparisons, matrices and maps. Country boundaries load online from Natural Earth.



