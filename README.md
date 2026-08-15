# Siliguri Urban Heat and Terrain Analysis

## Overview

This project investigates the spatial pattern of Land Surface Temperature (LST) in the Siliguri urban area and examines its relationship with vegetation, built-up surfaces, elevation, and terrain slope.

The analysis was carried out using Landsat 8/9 satellite data and ALOS World 3D (AW3D30) elevation data in QGIS.

## Study Area

The study focuses on the larger Siliguri urban area in West Bengal, India, including the Mahananda River corridor and surrounding urban and semi-urban areas.

## Objectives

- Map Land Surface Temperature (LST) across the study area.
- Analyze vegetation distribution using NDVI.
- Analyze built-up surface characteristics using NDBI.
- Examine the relationship between vegetation and surface temperature.
- Examine the relationship between built-up surfaces and surface temperature.
- Examine elevation and terrain characteristics in relation to LST.
- Analyze slope as a terrain context for understanding the urban heat pattern.

## Data Sources

### Landsat 8/9

The following Landsat-derived datasets were used:

- Band 4 (Red)
- Band 5 (Near Infrared)
- Band 6 (SWIR 1)
- Thermal Band 10
- NDVI
- NDBI
- Land Surface Temperature (LST)

### ALOS AW3D30

ALOS AW3D30 DEM data were used for:

- Elevation analysis
- Slope analysis

## Methodology

The project workflow was completed in QGIS.

### 1. NDVI Analysis

NDVI was derived using the Red and Near Infrared bands to identify spatial variation in vegetation.

The NDVI layer was compared visually with the LST layer to examine the relationship between vegetation cover and surface temperature.

### 2. NDBI Analysis

NDBI was derived using Near Infrared and SWIR bands to identify built-up surface characteristics.

The NDBI layer was compared with LST to examine the spatial relationship between built-up surfaces and higher surface temperature.

### 3. Elevation and LST

The ALOS AW3D30 elevation dataset was used to provide terrain context for the observed LST pattern.

The elevation distribution was compared with LST to identify whether differences in terrain elevation correspond with spatial variation in surface temperature.

### 4. Slope Analysis

Slope was derived from the ALOS AW3D30 DEM.

The slope map was used as a terrain-context layer to understand the physical characteristics of the study area and support interpretation of the urban heat pattern.

## Interpretation and Findings

### NDVI and LST

Areas with relatively higher vegetation generally correspond with comparatively lower surface temperatures, while areas with sparse vegetation tend to show relatively higher temperatures.

This indicates an observable cooling influence of vegetation within the study area.

### NDBI and LST

Areas characterized by stronger built-up signatures generally correspond with relatively higher LST values.

The comparison indicates that built-up surfaces contribute to the spatial concentration of warmer areas within the study region.

### Elevation and LST

The elevation comparison provides terrain context for the LST distribution.

Temperature variation is not controlled by elevation alone; the observed pattern also reflects land cover, vegetation, built-up surfaces, and local environmental conditions.

### Slope

The slope analysis shows that the study area is predominantly characterized by relatively gentle terrain, with steeper terrain occurring in localized areas.

Slope therefore provides supporting terrain context rather than being treated as the primary driver of the observed urban heat pattern.

## Key Findings

The integrated analysis indicates that urban heat patterns in Siliguri are spatially associated with land-cover and terrain characteristics.

- Vegetated areas generally show comparatively lower surface temperatures.
- Built-up areas generally show comparatively higher surface temperatures.
- Elevation provides additional terrain context for understanding temperature variation.
- Slope helps describe the terrain conditions across the study area.
- The combination of remote sensing indices and DEM-derived terrain variables provides a broader understanding of urban heat distribution.

## Outputs

The project includes:

- Study Area Location Map
- NDVI Map
- NDBI Analysis Map
- Land Surface Temperature Map
- Elevation Analysis Map
- Slope Analysis Map

## Software and Tools

- QGIS
- Landsat 8/9
- ALOS AW3D30 DEM
- Raster analysis
- Remote sensing indices
- Cartographic visualization

## Project Structure

```text
Siliguri-Urban-Heat-Terrain-Analysis/
│
├── Data/
│
├── Landsat/
│
├── Output_Maps/
│
├── QGIS_Project/
│
└── README.md
## Author

**Sk Shakil Murad**

M.Sc. in Applied Geology | Aspiring GIS & Remote Sensing Analyst
