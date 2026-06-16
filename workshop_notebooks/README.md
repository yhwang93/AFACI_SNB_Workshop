# GSN Workshop Tutorial Notebooks

All workshop code, input data, and generated outputs should live under this Google Drive folder:

`/content/drive/MyDrive/GSN_Workshop`

Local Google Drive folder on this computer:

`/Users/yuhaowang/Library/CloudStorage/GoogleDrive-yuhao.wang@umces.edu/My Drive/GSN_Workshop`

## Folder Structure

- `GSN_Workshop/workshop_notebooks/` - the 00-06 tutorial notebooks.
- `GSN_Workshop/data/` - public input data used by the notebooks. The notebooks read from this folder but should not write new files here.
- `GSN_Workshop/data/CSV_data/` - all CSV and Excel input tables.
- `GSN_Workshop/data/CROPGRIDS_TIF_maps/` - CROPGRIDS harvest-area raster inputs.
- `GSN_Workshop/data/NPKGRIDS_TIF_maps/` - NPKGRIDS nitrogen-rate raster inputs.
- `GSN_Workshop/data/World_Countries/` - national boundary shapefile inputs.
- `GSN_Workshop/outputs/` - all files created by the tutorial notebooks.
- `GSN_Workshop/outputs/rasters/` - generated GeoTIFF rasters and raster-derived tables.
- `GSN_Workshop/outputs/plots/` - PNG preview maps and figures.
- `GSN_Workshop/outputs/country_clips/` - country-specific clipped raster examples.
- `GSN_Workshop/outputs/interactive_maps/` - interactive HTML maps from notebook 06.

## Crop Scope

The workshop uses one consistent crop scope for input, removal, surplus, and NUE calculations: crops with nitrogen-content coefficients used in the crop-removal workflow. This keeps the budget internally consistent and avoids maintaining parallel crop-scope products in the teaching notebooks.

## Run Order

0. `00_Intro_Colab_Python_DataFrames_Spatial.ipynb`
1. `01_Deposition_Manure_Fertilizer.ipynb`
2. `02_Harvest_Area_and_N_Removal.ipynb`
3. `03_Biological_Nitrogen_Fixation.ipynb`
4. `04_Surplus_and_NUE.ipynb`
5. `05_Validation_and_Visualization.ipynb`
6. `06_Interactive_Map_Bonus.ipynb`

## Connection Between Notebooks

- `01` creates deposition, manure, fertilizer, harvest-area, and country-mask layers used by later notebooks.
- `02` creates harvest/removal layers used by `04` and `05`.
- `03` creates BNF layers used by `04` and `05`.
- `04` creates final total input, surplus, and NUE layers used by `05` and `06`.
- `05` validates and visualizes the full workflow outputs.
- `06` creates optional interactive HTML maps from the raster outputs.

## Package Installation Notes

Google Colab already includes common packages such as `numpy`, `pandas`, and `matplotlib`. Notebooks `01`-`06` check only for extra spatial or optional packages and install them only if missing.
