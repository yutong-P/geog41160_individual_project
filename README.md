# Spatial Autocorrelation and Hotspot Analysis of Ship Activity in the Singapore Strait

**Module:** GEOG41160 – Python for GIS  
**Author:** Yutong Pan  
**University:** University College Dublin

## 1. Project Overview

This project investigates the spatial distribution and clustering of ship activity in the Singapore Strait using Python and GIS methods.

Global Moran's I is used to examine overall spatial autocorrelation, while Getis-Ord Gi* is used to identify significant hotspots and coldspots.

## 2. Data Sources

- World Bank Global Ship Density dataset, January 2015 – February 2021.
- GSHHG coastline dataset, high-resolution Level 1 polygons.

The original datasets are not included in this repository due to their large file sizes.

Download links, data licences and download dates: [To be confirmed and added].

Place the original datasets in the following locations before running the program:

- `data/raw/shipdensity_global/shipdensity_global.tif`
- `data/raw/coastline/h/GSHHS_h_L1.shp`

Keep the associated shapefile components in the same folder.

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
