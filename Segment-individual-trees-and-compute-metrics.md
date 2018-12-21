> Document updated on December 21th 2018 and up-to-date with `lidR v2.0.0`

The following example shows how to process your file entirely in the R environment using the `lidR` package. The file used in this work can be downloaded [here](http://quantitativeecology.org/wp-content/uploads/2015/07/Example.las). This work is the "`lidR` version" of the blog article published on [quantitative ecology.org](http://quantitativeecology.org/using-rlidar-and-fusion-to-delineate-individual-trees-through-canopy-height-model-segmentation/). We will use the same file to do (almost) the same things but using fewer lines of code.

## Preprocessing

### Read the file

First we need to read the file. For this we only need the spatial coordinates. `ScanAngle`, `Intensity` and so on are not useful. While `Classification` of the points is important for computing the digital terrain model, this task was not already done so we must perform that task ourselves.

```r
library(lidR)

las <- readLAS("Example.las")
plot(las)
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/3D/plot-arizona-raw.png" width="600px" />

### Classify ground points

`lasground` provides a several algorithm to classify ground points. This function is convenient for small-to-medium plots like the one we are processing but I do not recommend it for large catalog of file files. Here we use the `csf` algorithm because it works well without need to tune the parameters.

```r
las <- lasground(las, csf())
plot(las, color = "Classification")
```

### Height normalize the dataset

We need to set the ground at 0. We could subtract the DTM to obtain ground points at 0 but here we won't use a DTM but we will rather interpolate each point exactly.

It is important to notice here that neither the ground classification nor the DTM interpolation where performed using a buffer around the region of interest. Thus we can expect a poor height normalization at the egdes of the dataset. But we will consider that fair enough for the purpose of this tutorial.

```r
las <- lasnormalize(las, tin())
plot(las)
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/3D/plot-arizona-normalized.png" width="600px" />

## Tree segmentation

There are several methods to segment the tree in `lidR` the following will use a watershed, that is far to be the best, but is good enough for this easy to segment example.

###  Compute a canopy height model

In the next steps we will use an algorithm that requires an canopy height model. This step can be skipped if you chose an algorithm that performed the segmentation at the point cloud level. So, let's compute a digital surface model with the pit-free algorithm (see also [canopy height models in lidR](https://github.com/Jean-Romain/lidR/wiki/Rasterizing-perfect-canopy-height-models)).

```r
algo <- pitfree(thresholds = c(0,10,20,30,40,50), subcircle = 0.2)
chm  <- grid_canopy(las, 0.5, algo)
plot(chm, col = height.colors(50))
```

Optionally we can smooth this CHM using the `raster` package

```r
# smoothing post-process (e.g. two pass, 3x3 median convolution)
ker <- matrix(1,3,3)
chm <- focal(chm, w = ker, fun = median)
chm <- focal(chm, w = ker, fun = median)

plot(chm, col = height.colors(50)) # check the image
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/CHM/chm-arizona-smothed.png" width="600px" />

### Segment the trees

The segmentation can be achieved with `lastrees`. Here I chose the `watershed` algorithm with a threshold of 4 meters. The point cloud has been updated and each point now has a number that refers to an individual tree (`treeID`). Points that not trees are assigned the id value `NA`.

```r
algo <- watershed(chm, th = 4)
las  <- lastrees(las, algo)

# remove points that are not assigned to a tree
trees <- lasfilter(las, !is.na(treeID))

plot(trees, color = "treeID", colorPalette = pastel.colors(100))
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/ITS/its-arizona-point-cloud-based.png" width="600px" />

### Compute some metrics and hulls

```r
metric <- tree_metrics(las, .stdtreemetrics)
hulls  <- tree_hulls(las)
hulls@data <- dplyr::left_join(hulls@data, metric@data)

spplot(hulls, "Z")
```

<img src="https://i.ibb.co/p3fFRz9/its-arizona-hulls-metrics.png" width="600px" />


### Deal with a raster

In the previous example, even if the segmentation is done using a canopy height model, the classification has been made on the point cloud. This is because lidR is a point cloud oriented library. But one may want to get the raster to work with rasters. In that case the function `watershed` can be used standalone:

```r
crowns <- watershed(chm, th = 4)()
plot(crowns, col = pastel.colors(100))
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/ITS/its-arizona-chm-based.png" width="600px" />

Once you are working with rasters the lidR package is not implied anymore. User can rely on the `raster` package for further analysis. For example:

```r
contour <- rasterToPolygons(crowns, dissolve = TRUE)

plot(chm, col = height.colors(50))
plot(contour, add = T)
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/NICE/its-arizona-chm-contour.png" width="600px" />
