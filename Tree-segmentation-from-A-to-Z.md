The following example shows how to process your file 100% in R environment using the `lidR` package. The file used in this work can be downloaded [here](http://quantitativeecology.org/wp-content/uploads/2015/07/Example.las). This work is the "lidR version" of the blog article published on [quantitative ecology.org](http://quantitativeecology.org/using-rlidar-and-fusion-to-delineate-individual-trees-through-canopy-height-model-segmentation/). We will use the same file to do (almost) the same things but with fewer code.

## Read the file

First we need to read the file. In this work we only need the spatial coordinates. `ScanAngle`, `Intensity`and so on are not useful. The `Classification` of the points is important to compute the digital terrain model but the points were not classified. We must perform that task ourselves.

```r
library(lidR)

las = readLAS("Example.las")
plot(las)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-lasoriginal.png)

## Classify ground points

This is the tricky part of the workflow. `lidR` does not provide functions to classify ground points yet (but work in progress). `lidRExtra` does but this package is very hard to install on Windows (because everything is so hard on Windows). I didn't succeed myself so I cannot submit this package to the CRAN. For GNU/Linux user it's easy to install it [see the github page](https://github.com/Jean-Romain/lidRExtra). If you are able to install this package then you can classify ground points. Otherwise you must use another external software to perform this task.

```r
library(lidRExtra)

lasground(las, MaxWinSize = 10, InitDist = 0.05, CellSize = 7)
```

## Compute a digital terrain model

The points are now classified as ground and not ground. We can compute a digital terrain model by interpolating ground points with `grid_terrain`. Here I chose the kriging algorithm with 8 nearest neighbors.

```r
dtm = grid_terrain(las, method = "kriging", k = 8)
plot3d(dtm)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-dtm.png)

## Normalize the dataset

Substract the DTM to get a ground at 0.

```r
lasnorm = lasnormalize(las, dtm)
plot(lasnorm)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-normalized.png)

## Compute a canopy image

In the next steps we will used an algorithm that requires an image of the canopy. This step can be skipped if you choose an algorithm that performed the segmentation at the point cloud level. So let compute a digital surface model with `grid_canopy`.

Here I choose to use all the features provided by the function (subcircle + interpolation). Then a smoothing of the image enable better performances.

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

## Segment trees

The segmentation can be achieved with `lastrees`. Here I chose the `watershed` algorithm with a threshold of 4 meters. And I chose to return a extra raster image of the sementation (`extra = TRUE`). The point cloud has been updated and each point have now and number that refer to a tree (`treeID`). Those points that are not a tree have an id equal to `NA`.

```r
crowns = lastrees(lasnorm, "watershed", chm, th = 4, extra = TRUE)

# remove point that are not from a tree
tree = lasfilter(lasnorm, !is.na(treeID))

plot(tree, color = "treeID", colorPalette = pastel.colors(100))
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-trees.png)

# Optionally

```r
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

# ground classification (require lidRExtra)
lidRExtra::lasground(las, MaxWinSize = 10, InitDist = 0.05, CellSize = 7)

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
lastrees(las, "watershed", chm, th = 4)

# display
tree = lasfilter(las, !is.na(treeID))
plot(tree, color = "treeID", colorPalette = pastel.colors(100), size = 1)

# More stuff
library(raster)
contour = rasterToPolygons(crowns, dissolve = TRUE)

plot(chm, col = height.colors(50))
plot(contour, add = T)
```
