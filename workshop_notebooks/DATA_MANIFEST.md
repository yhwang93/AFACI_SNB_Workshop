# GSN Workshop Data Manifest

This workshop package is self-contained under:

`/content/drive/MyDrive/GSN_Workshop`

Local Google Drive folder on this computer:

`/Users/yuhaowang/Library/CloudStorage/GoogleDrive-yuhao.wang@umces.edu/My Drive/GSN_Workshop`

## Included Notebooks

The teaching notebooks are in:

`GSN_Workshop/workshop_notebooks/`

## Included Input Data

The notebooks read public input data from:

`GSN_Workshop/data/`

Included source data and read locations:

- `World_Countries/`
  - country boundary shapefile files needed by `geopandas.read_file()`.
  - main file used by the notebooks: `World_Countries/World_Countries.shp`.
- `CROPGRIDS_TIF_maps/`
  - CROPGRIDS harvest-area GeoTIFF rasters.
  - expected filename pattern: `*_harvarea.tif`.
- `NPKGRIDS_TIF_maps/`
  - NPKGRIDS nitrogen fertilizer rate GeoTIFF rasters.
  - expected filename pattern: `*__Nrate.tif`.
- `CSV_data/`
  - all CSV and Excel input tables used by notebooks `01`, `02`, `03`, and `05`.
  - `Environment_Cropland_nutrient_budget_E_All_Data_NOFLAG.csv`
  - `Production_Crops_Livestock_E_All_Data_NOFLAG.csv`
  - `CROPS_matching_v17.xlsx`
  - `ISO_M49.csv`
  - `World_crop_coefficients_for_UN_FAO.csv`
  - `Regions.xlsx`
  - `FAO crop cross check.xlsx`

Current table path pattern in the notebooks:

`CSV_DIR = os.path.join(DATA_DIR, 'CSV_data')`

Raster folder path pattern:

- `CROPGRID_DIR = os.path.join(DATA_DIR, 'CROPGRIDS_TIF_maps')`
- `NPKGRID_DIR = os.path.join(DATA_DIR, 'NPKGRIDS_TIF_maps')`

## Generated Outputs

Notebook outputs are written to:

- `GSN_Workshop/outputs/rasters/`
- `GSN_Workshop/outputs/plots/`
- `GSN_Workshop/outputs/country_clips/`
- `GSN_Workshop/outputs/interactive_maps/`

No tutorial output should be written back into `GSN_Workshop/data/`.

## Main Raster Outputs

Notebook `01` creates:

- Asia country mask: `tutorial_country_mask_m49.tif`
- harvest area: `Asia_Total_Harvest_Area.tif`
- deposition total: `Asia_Nitrogen_Deposition_Total.tif`
- manure total: `Asia_Nitrogen_Manure_Total.tif`
- NPK fertilizer total: `Asia_Nitrogen_Fertilizer_NPK_Total.tif`

Notebook `02` creates:

- `Asia_Nitrogen_Removal_Total.tif`
- `Asia_Nitrogen_Removal_Rate_CellArea_kg_ha.tif`
- crop-level removal rasters in `outputs/rasters/Tutorial_Crop_N_Removal/`

Notebook `03` creates:

- `Asia_Nitrogen_Fixation_Total.tif`
- `Asia_Nitrogen_Fixation_Rate_CellArea_kg_ha.tif`
- crop-level BNF rasters in `outputs/rasters/Tutorial_Crop_BNF/`

Notebook `04` creates:

- `Asia_Nitrogen_Inputs_Total.tif`
- `Asia_Nitrogen_Inputs_Rate_CellArea_kg_ha.tif`
- `Asia_Nitrogen_Inputs_Rate_HarvArea_kg_ha.tif`
- `Asia_Nitrogen_Surplus_Total.tif`
- `Asia_Nitrogen_Surplus_Rate_CellArea_kg_ha.tif`
- `Asia_Nitrogen_Surplus_Rate_HarvArea_kg_ha.tif`
- `Asia_Nitrogen_Use_Efficiency.tif`

## Output Folder Purposes

- `outputs/rasters/`
  - main GeoTIFF products, including Asia mask, nitrogen inputs, harvest/removal, BNF, surplus, and NUE rasters.
- `outputs/plots/`
  - static PNG maps and validation figures for quick visual checks.
- `outputs/country_clips/`
  - country-specific clipped raster examples and small summary CSV files created by clipping sections.
- `outputs/interactive_maps/`
  - HTML maps created by notebook `06`.
