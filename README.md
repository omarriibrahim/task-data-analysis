# Omar Ibrahim — Data Acquisition & Cleaning

## Run
1. Install Python 3.10+.
2. Open a terminal in this folder.
3. Run `pip install -r requirements.txt`.
4. Run `jupyter notebook`.
5. Open `notebooks/01_data_cleaning.ipynb` and run all cells from top to bottom.

The notebook downloads the January 2025 NYC TLC Yellow Taxi Parquet file and the taxi zone lookup CSV into `data/raw/` if they are not already present. It then creates the cleaned Parquet file and documentation in `data/processed/` and `reports/`.

## Important
The raw data is not included because it is a large official source file; the notebook downloads it when run. The cleaning thresholds are explicitly documented and should be approved by the project team/instructor.
