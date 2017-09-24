The following example shows how to process your file entirely in the R environment using the `lidR` package. The file used in this work can be downloaded [here](http://quantitativeecology.org/wp-content/uploads/2015/07/Example.las). This work is the "lidR version" of the blog article published on [quantitative ecology.org](http://quantitativeecology.org/using-rlidar-and-fusion-to-delineate-individual-trees-through-canopy-height-model-segmentation/). We will use the same file to do (almost) the same things but using fewer lines of code.

## Read the file

First we need to read the file. For this we only need the spatial coordinates. `ScanAngle`, `Intensity`and so on are not useful. While `Classification` of the points is important for computing the digital terrain model, this is not already done so we must perform that task ourselves.

```r
library(lidR)

las = readLAS("Examphttps://grisebouille.net/le.las")
plot(las)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-lasoriginal.png)

## Classify ground points

`lasground` provides a progressive morphological filter to classify ground points.

```r
lasground(las, MaxWinSize = 10, InitDist = 0.05, CellSize = 7)
```

## Compute a digital terrain model

The points are now classified as ground and non-ground. We can compute a digital terrain model by interpolating ground points with `grid_terrain`. Here I chose the knnidw algorithm with 10-nearest neighbors.

```r
dtm = grid_terrain(las, method = "knnidw", k = 10L)
plot3d(dtm)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-dtm.png)

## Normalize the dataset

Subtract the DTM to obtain ground points at 0. Here I do not use a DTM but I rather interpole each point exactly.

```r
lasnorm = lasnormalize(las, method = "knnidw", k = 10L)
plot(lasnorm)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-normalized.png)

## Compute a canopy image

In the next steps we will use an algorithm that requires an image of the canopy. This step can be skipped if you chose an algorithm that performed the segmentation at the point cloud level. So, let's compute a digital surface model with `grid_canopy`.

Here I use all the features provided by the function (subcircle + interpolation), then smooth the image for better performance. For more details about canopies features see also [[Rasterizing perfect canopy height models]].

```r
chm = grid_canopy(lasnorm, res = 0.5, subcircle = 0.2, na.fill = "knnidw", k = 4)
chm = as.raster(chm)

# smoothing post-process (e.g. 2x mean)
kernel = matrix(1,3,3)
chm = raster::focal(chm, w = kernel, fun = mean)
chm = raster::focal(chm, w = kernel, fun = mean)

raster::plot(chm, col = height.colors(50)) # check the image
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-dsm.png)

## Tree segmentation

The segmentation can be achieved with `lastrees`. Here I chose the `watershed` algorithm with a threshold of 4 meters. The point cloud has been updated and each point now has a number that refers to an individual tree (`treeID`). Points that not trees are assigned the id value `NA`.

```r
lastrees(lasnorm, "watershed", chm, th = 4)

# remove points that are not assigned to a tree
tree = lasfilter(lasnorm, !is.na(treeID))

plot(tree, color = "treeID", colorPalette = pastel.colors(100))
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-trees.png)

# Optionally

Optionally you can return extra output from `lastrees`

```r
crown = lastrees(lasnorm, "watershed", chm, th = 4, extra = TRUE)

library(raster)

# get contours as a SpatialPolygonsDataFrame
# (take a while to run)
contour = rasterToPolygons(crowns, dissolve = TRUE)

plot(chm, col = height.colors(50))
plot(contour, add = T)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treesegcontour.png)

# Code

```r
library(lidR)

# read file
las = readLAS("Example.las")

# ground classification
lasground(las, MaxWinSize = 10, InitDist = 0.05, CellSize = 7)

# normalization
dtm = grid_terrain(las, method = "kriging", k = 8)
lasnorm = lasnormalize(las, dtm)

# compute a canopy image
chm = grid_canopy(lasnorm, res = 0.5, subcircle = 0.2, na.fill = "knnidw", k = 4)
chm = as.raster(chm)
kernel = matrix(1,3,3)
chm = raster::focal(chm, w = kernel, fun = mean)
chm = raster::focal(chm, w = kernel, fun = mean)

# tree segmentation
crowns = lastrees(las, "watershed", chm, th = 4, extra = TRUE)

# display
tree = lasfilter(las, !is.na(treeID))
plot(tree, color = "treeID", colorPalette = pastel.colors(100), size = 1)

# More stuff
library(raster)
contour = rasterToPolygons(crowns, dissolve = TRUE)

plot(chm, col = height.colors(50))
plot(contour, add = T)
```
