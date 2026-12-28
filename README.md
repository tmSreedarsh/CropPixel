<p align="center"><img src="croppixel_logo.png" alt="CropPixel - From clusters to crop classes" width="640"></p>

# CropPixel

**A QGIS plugin that turns the clusters of a satellite image into crop classes.**

An unsupervised classification gives an image with hundreds of numbered clusters. Somebody must look at each cluster, decide which crop it is, and make the final map. CropPixel puts everything needed for this work into one window.

## What it is used for

- Checking an unsupervised classification against satellite images of many dates
- Giving each cluster a crop class and a colour
- Making the final crop map, and one map for each crop
- Keeping only farm land in an image

## What it can do

### See the images

| Tool | Use |
|---|---|
| **Two linked maps** | The clusters on one side, the satellite image on the other. Both move together |
| **Add folder** | Finds the images of an area by itself and opens them |
| **Next date and Play** | Goes through all image dates one by one, or plays them like a film |
| **Inquire and graph** | Shows the values of a point and how the crop grew over the season |
| **Satellite photo and Street View** | Helps to see what is really on the ground |
| **Best bands** | Suggests the three bands with little cloud and clear colours |
| **Compare in browser** | Shows all band combinations of an image side by side |

### Name the clusters

| Tool | Use |
|---|---|
| **Class buttons** | Click a cluster, then click its class |
| **Draw around clusters** | Names many clusters at once |
| **Cluster table** | All clusters with their colour, class and area |
| **Show one cluster alone** | Hides all the others |
| **Undo and redo** | Takes back a wrong class or colour |

### Make the final files

| Tool | Use |
|---|---|
| **Recode** | Makes the crop map from the named clusters, as `.img` or `.tif` |
| **Mask** | Keeps only the wanted land, for example farm land |
| **Clean the map** | Takes out roads, water, houses and very small spots |

### Keep the work safe

- Class names, colours and the project save themselves
- Older versions are kept with date and time
- The original images are never changed

## How the work goes

1. Add the folder of the area
2. Compare the clusters with the images of all dates
3. Give each cluster a class
4. Recode, and the crop map is ready

## Made for

QGIS 3.44 on Windows. Version 1.1.0. The plugin has its own step-by-step guide that works without internet.

## Download

The plugin and its code are **not available for download**. This page only explains what CropPixel does.

© 2026 CropPixel. All rights reserved.
