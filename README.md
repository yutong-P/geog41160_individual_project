# Spatial Autocorrelation and Hotspot Analysis of Ship Activity in the Singapore Strait

**Module:** GEOG41160 – Python for GIS  
**Author:** Yutong Pan  
**University:** University College Dublin

## 1. Project Overview

This project investigates the spatial distribution and clustering of ship activity in the Singapore Strait using Python and GIS methods.

Global Moran's I is used to examine overall spatial autocorrelation, while Getis-Ord Gi* is used to identify significant hotspots and coldspots.

## 2. Data Sources

**[World Bank – Global Shipping Traffic Density](https://datacatalog.worldbank.org/search/dataset/0037580/global-shipping-traffic-density)**

- Coverage: All ship categories, January 2015 to February 2021
- Spatial resolution: 0.005° × 0.005°
- Licence: CC BY 4.0

The global raster is excluded from this repository due to its size.
Download the Global Ship Density ZIP file, extract `shipdensity_global.tif`
and place it in the following directory:

`data/raw/shipdensity_global/`

**[GSHHG v2.3.7 – Shoreline Data](https://www.soest.hawaii.edu/wessel/gshhg/)**

- Resolution: High-resolution Level 1 shoreline polygons
- Licence: GNU LGPL v3 or later

Download the shapefile distribution and place `GSHHS_h_L1.shp`
and its associated `.shx`, `.dbf` and `.prj` files in:

`data/raw/coastline/h/`


## 3. Python Environment

The project uses the `geog41160` Conda environment with Python 3.12.12.

Required Python libraries:

- NumPy
- Pandas
- GeoPandas
- Rasterio
- Matplotlib
- SciPy
- LibPySAL
- ESDA

## 4. How to Run

1. Download the original datasets and place them in the specified folders.
2. Open the project folder in VS Code or JupyterLab.
3. Open `main.ipynb`.
4. Select the `geog41160` Python environment.
5. Restart the kernel and run all cells from top to bottom.

The program automatically processes the data, performs spatial analysis, validates the results and saves the outputs.

## 5. Project Structure

| File or folder | Description |
|---|---|
| `main.ipynb` | Main Python program |
| `data/raw/` | Original datasets |
| `data/processed/` | Processed raster datasets |
| `documentation/` | Dataset documentation |
| `output/` | Maps, figures and statistical results |
| `.gitignore` | Excludes large datasets and temporary files |
| `README.md` | Project information and instructions |

## 6. Outputs

The program generates the following files:

- `Land_Masking_Comparison.png`
- `Distribution_Comparison.png`
- `Singapore_Strait_Hotspots.png`
- `Singapore_Strait_Zscores.png`
- `Moran_Results.csv`
- `Hotspot_Results.csv`

## 7. Main Results

- Number of analysed water pixels: 16,404
- Global Moran's I (raw density): 0.859504
- Global Moran's I (square-root density): 0.8577
- Permutation p-value: 0.001
- Significant hotspot pixels: 4,290
- Significant coldspot pixels: 5,464
- Non-significant pixels: 6,650

The manually calculated Global Moran's I was consistent with the PySAL result.

## 8. Limitations

The analysis uses aggregated historical AIS records rather than real-time ship movements. The results may also be influenced by spatial resolution, coastline accuracy and the selected spatial weights.

Local Gi* significance is estimated using a normal approximation, followed by FDR correction.
