> Document updated on June 10th 2018 and up-to-date with `lidR v1.5.0`

> You may also be interested by: [[lastrees]]

The following example shows how to process your file entirely in the R environment using the `lidR` package. The file used in this work can be downloaded [here](http://quantitativeecology.org/wp-content/uploads/2015/07/Example.las). This work is the "`lidR` version" of the blog article published on [quantitative ecology.org](http://quantitativeecology.org/using-rlidar-and-fusion-to-delineate-individual-trees-through-canopy-height-model-segmentation/). We will use the same file to do (almost) the same things but using fewer lines of code.

## Preprocessing

### Read the file

First we need to read the file. For this we only need the spatial coordinates. `ScanAngle`, `Intensity` and so on are not useful. While `Classification` of the points is important for computing the digital terrain model, this task was not already done so we must perform that task ourselves.

```r
library(lidR)

las = readLAS("Example.las")
plot(las)
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-lasoriginal.png" width="700px" />

### Classify ground points

`lasground` provides a progressive morphological filter to classify ground points. This is convenient for tiny plots like the one we are processing but I do not recommend it for larger files. Here I set the parameter with a trial and error method.

```r
ws = seq(3, 12, 3)
th = seq(0.1, 0.4, length.out = length(ws))
lasground(las, "pmf",ws, th)

plot(las, color = "Classification")
```

### Height normalize the dataset

We need to set the ground at 0. We could subtract the DTM to obtain ground points at 0 but here we won't use a DTM but we will rather interpolate each point exactly.

It is important to notice here that neither the ground classification nor the DTM interpolation where performed using a buffer around the region of interest. Thus we can expect a poor height normalization at the egdes of the dataset. But we will consider that fair enough for the purpose of this tutorial.

```r
lasnormalize(las, method = "delaunay")
plot(las)
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-normalized.png" width="700px" />

## Tree segmentation

There are several methods to segment the tree in `lidR` the following will use a watershed, that is far to be the best, but is good enough for this easy to segment example (see also [[lastrees]]).

###  Compute a canopy height model

In the next steps we will use an algorithm that requires an image of the canopy. This step can be skipped if you chose an algorithm that performed the segmentation at the point cloud level. So, let's compute a digital surface model with the pit-free algorithm (see also [canopy height models in lidR](https://github.com/Jean-Romain/lidR/wiki/Rasterizing-perfect-canopy-height-models)).

```r
chm = grid_tincanopy(las, thresholds = c(0, 10,20,30,40,50), subcircle = 0.2)
plot(chm)
```

Optionally we can smooth this CHM using the `raster` package

```r
chm = as.raster(chm)

# smoothing post-process (e.g. two pass, 3x3 median convolution)
kernel = matrix(1,3,3)
chm = raster::focal(chm, w = kernel, fun = median)
chm = raster::focal(chm, w = kernel, fun = median)

raster::plot(chm, col = height.colors(50)) # check the image
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-dsm.png" width="700px" />

### Segment the trees

The segmentation can be achieved with `lastrees`. Here I chose the `watershed` algorithm with a threshold of 4 meters. The point cloud has been updated and each point now has a number that refers to an individual tree (`treeID`). Points that not trees are assigned the id value `NA` (see also [[lastrees]]).

```r
lastrees(las, "watershed", chm, th = 4)

# remove points that are not assigned to a tree
tree = lasfilter(las, !is.na(treeID))

plot(tree, color = "treeID", colorPalette = pastel.colors(100))
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treeseg-trees.png" width="700px" />

### Deal with a raster

In the previous example, even if the segmentation is done using a canopy height model, the classification has been made on the point cloud. One may want to get the intermediate results used internally. You can return extra output from `lastrees` (you should really read [[lastrees]]).

```r
crowns = lastrees(las, "watershed", chm, th = 4, extra = TRUE)

# The folowing is based on the raster package, not lidR

library(raster)

# get contours as a SpatialPolygonsDataFrame
# (take a while to run)
contour = rasterToPolygons(crowns, dissolve = TRUE)

plot(chm, col = height.colors(50))
plot(contour, add = T)
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/treesegcontour.png" width="700px" />

# Code

```r
library(lidR)

# read file
las = readLAS("Example.las")

# ground classification
ws = seq(3, 12, 3)
th = seq(0.1, 0.4, length.out = length(ws))
lasground(las, "pmf",ws, th)

# normalization
lasnormalize(las, method = "delaunay")

# compute a canopy image
chm = grid_tincanopy(las, thresholds = c(0,10,20,30,40,50), subcircle = 0.2)
chm = as.raster(chm)
kernel = matrix(1,3,3)
chm = raster::focal(chm, w = kernel, fun = median)
chm = raster::focal(chm, w = kernel, fun = median)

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
