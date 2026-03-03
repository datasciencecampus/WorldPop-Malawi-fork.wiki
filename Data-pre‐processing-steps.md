Run in this order:

`01_Raster_Mosaicking_Buildings_2018.R`  - successfully run

`01_Raster_Mosaicking_Buildings_2024.R` - successfully run

`01_Raster_Mosaicking_Workflow_2018.R` - successfully run

`01_Raster_Mosaicking_Workflow_2024.R` - successfully run

`00_Data_Processing.R` - successfully run

`00_Data_Processing2.R`

`04_Rasterize.R`

`02_Covariates_Extraction.R`

AI was used to generate this content.


### 1. Raster_Mosaicking_Buildings
-----------------------
Builds a buffered Malawi boundary (or loads it if already present), aligns it to a reference building raster, then mosaics 2018 or 2023 building rasters from Malawi + neighboring countries into a single Malawi-focused raster per variable(1), cropping and masking to the buffered boundary before saving. The idea is to take the  Malawi building file to create a "Malawi" boundary + taking files for all the neighboring countries so that the Malawi boundary can be extended by 10 km into each neighboring country. This is to stop any edge issues.

(1)The “variables” are derived from the raster name suffix after the first three country letters, e.g.
- buildings_count_2018_glv2_5_t0_5_C_100m_v1.tif
- buildings_count_BCB_gl_100m_v1_1.tif
- buildings_count_BCB_ms_100m_v1_1.tif

Zambia only has the first variable, while the other three appear in Malawi/Mozambique/Tanzania. The script will still attempt to mosaic all three variables based on the union of file names.

From WP website covatiate information: https://hub.worldpop.org/project/categories?id=14:
- *BCB_gl: Gridded maps of building patterns - Google (BCB)*
	Building metrics are calculated based on the pixel in which their respective centroids are located (Building Centroid Based – BCB method), or the pixel(s) that their geometries intersect (Pixel Intersected Based – PIB method). For buildings that straddle multiple grid cells, the grid cell in which the buildings' centroids are located will be allocated the area value. Note: For the BCB method, total building area may exceed the area of a grid cells if the centroid of a large building falls within the grid cell.

- *BCB_ms: Gridded maps of building patterns - Microsoft (BCB)*
	The value of each grid cell represents the count of buildings within respective grid cells divided by the grid cell's area, based on the two methods (PIB/BCB). Building metrics are calculated based on the pixel in which their respective centroids are located (Building Centroid Based – BCB method), or the pixel(s) that their geometries intersect (Pixel Intersected Based – PIB method).

- *glv2*:
		From Ortis: `mwi_buildings_count_2023_glv2_5_t0_5_C_100m_v1.tif` is a new file I created by mosaicking `buildings_count_2018_glv2_5_t0_5_C_100m_v1.tif` files from Malawi, Tanzania, Mozambique and Zambia. You will not find it on the WorldPop server. Running this script `01_Raster_Mosaicking_Buildings_2018` create this file.

**Potential issue:** This script takes all the raster files for all the countries and uses the first file's CRS to  Get the CRS of the first raster (CMR) and reproject all rasters to the CRS of the first raster. If order changes and that file has a different CRS?

#### `01_Raster_Mosaicking_Buildings_2018.R`

**Inputs**
- Boundary shapefile: `data/Shapefiles/Country_Shapefile_Buffer_10km.shp` (loaded if present; otherwise generated via `generate_buffered_country_boundary()` in [utils.R](vscode-file://vscode-app/c:/Users/baizaa/AppData/Local/Programs/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html)) made from `2018_MPHC_EAs_Final_for_Use.shp`
- Reference raster for CRS: `data/Malawi_Covs/2018_Buildings/mwi_buildings_count_2018_glv2_5_t0_5_C_100m_v1.tif.`
- All `.tif` rasters in:
    - `data/Malawi_Covs/2018_Buildings`
    - `data/Tanzania_Covs/2018_Buildings`
    - `data/Mozambique_Covs/2018_Buildings`
    - `data/Zambia_Covs/2018_Buildings `

**Outputs**
- Mosaicked, cropped, masked rasters written to `data/Mosaic_Buildings_2018`, named with prefix `MOS_MLW` + the shared suffix of the input raster names (after stripping the first 3 characters).

#### `01_Raster_Mosaicking_Buildings_2024.R` 

**Inputs**
- Boundary shapefile same as in the above section
- Reference raster for CRS: data/Malawi_Covs/2024_Buildings/mwi_buildings_count_2023_glv2_5_t0_5_C_100m_v1.tif.
- All `.tif` rasters in:
    - data/Malawi_Covs/2024_Buildings
    - data/Mozambique_Covs/2024_Buildings
    - data/Tanzania_Covs/2024_Buildings
    - data/Zambia_Covs/2024_Buildings  

**Outputs**
- Mosaicked, cropped, masked rasters written to data/Mosaic_Buildings_2024, named `MOS_MLW` + the shared suffix of the input raster names (after stripping the first 3 characters). 

### Raster_Mosaicking_Workflow
-----------------------
These scripts are doing a similar thing to the `Raster_Mosaicking_Buildings` but for the other covariate datasets. Essentially, it finds each unique raster name (after trimming the first 3 characters of filenames), it mosaics the matching rasters across countries (Malawi, Mozambique, Tanzania, Zambia), crops and masks to the Malawi boundary, and writes the result to the 2018 or 2024 mosaic output folder.

**Assumptions**
1. Filenames across country folders share the same suffix after removing the first 3 characters; this is used to match rasters for mosaicking.
2. Output filenames start with 7 characters that can be trimmed for comparison; the script expects this to align with files_trim logic.
3. All relevant covariate rasters are .tif and live directly in the specified folders (no deeper subfolders).
4. The first raster found for a given name has the desired CRS; all others can be safely reprojected to it without loss.
5. The reference building raster exists and is readable; its CRS is valid for reprojecting the boundary.
6. Mosaic order with fun="first" is acceptable; overlapping pixels keep the first raster’s value.
7. The output directory can be created and overwritten without issues.

#### `01_Raster_Mosaicking_Workflow_2018.R`
**Inputs**
Boundary shapefile (read or generated): data/Shapefiles/Country_Shapefile_Buffer_10km.shp
Reference raster for CRS (if ordered the same): data/Malawi_Covs/2024_Buildings/mwi_buildings_count_2023_glv2_5_t0_5_C_100m_v1.tif
Source covariate rasters (all .tif):
- data/Malawi_Covs/2018_Covariates
- data/Mozambique_Covs/2018_Covariates
- data/Tanzania_Covs/2018_Covariates
- data/Zambia_Covs/2018_Covs

**Outputs**
Mosaicked, cropped, masked rasters written to `Mosaic_Covariates_2018` with names like `MOS_MLW<raster_name>`.

#### `01_Raster_Mosaicking_Workflow_2024.R`
**Inputs**

Boundary shapefile (read or generated): data/Shapefiles/Country_Shapefile_Buffer_10km.shp
Reference raster for CRS: data/Malawi_Covs/2024_Buildings/mwi_buildings_count_2023_glv2_5_t0_5_C_100m_v1.tif
Source covariate rasters (all .tif):
- data/Malawi_Covs/2024_Covariates
- data/Mozambique_Covs/2024_Covariates
- data/Tanzania_Covs/2024_Covariates
- data/Zambia_Covs/2024_Covs

**Outputs**
Mosaicked, cropped, masked rasters written to Mosaic_Covariates_2024 with names like MOS_MLW<raster_name>.

### 04_Covs_Stack_Raster_cropping
