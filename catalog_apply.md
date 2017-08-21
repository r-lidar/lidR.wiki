
***

**Work in progress. Nothing is up to date neither with version 1.2.x nor 1.3.0. I'm updating to 1.3.0**

***

# Process all the files of a catalog

The function `catalog_apply` enable to analyze all the tiles of a [[catalog]] in a parallelized loop and a continuous way (no edge effects between tiles). This page explain, step by step, how to apply a user define routine over an entire catalog.

## Concept

The inputs of the `catalog_apply` function are a `Catalog`  (obviously)  and a user defined function. This function must respect a simple template: its first argument must expect a `LAS` object. The internal routine take care of feeding the user's function with parts of the catalog (called clusters). Then, the user can do whatever he want in this function with the `LAS` objects provided sequentially by the internal routine. 

The internal routine is a natively parallelized loop on multi-cores. The user do not need to take care of that.

Here a pseudo code:

```r
# Load a catalog
mycatalog = catalog("path/to/a/folder")

# Create a user define function to process point clouds.
myfunction = function(las)
{
  # do something with the las point cloud
  return(something)
}

# Apply your function. catalog_apply take care of feeding your function.
output = catalog_apply(mycatalog, myfunction)
```

## Settings

As any other function which can be applied over an entire catalog, the function virtually split the catalog in sub-parts (clusters). To manage the size of these clusters the lidR package provides global options with `catalog_options()`. This function enable to choose also the number of cores or a size of the buffer around each clusters

```r
# Here I set the setting to one core, with cluster of 500 by 500 m and a buffer around these cluster of 15 m
catalog_options(buffer = 15, multicore = 1, tiling_size = 500)
````

## Buffer


The clusters can be buffered. When the clusters are buffered, the point cloud (LAS object) provided to the user defined function has an extra column which state, for each point, if the point is a point of the buffered area or a point of the cluster area. The cluster area is the region of interest but depending on the process, adding a buffer enable to apply algorithms without edge effect.

However, because the user can do whatever he want in his function, there is no predefined internal routine to remove the buffer at the end of the process and the user must consider this point himself.

## Illustrated example from the documentation

The example in the documentation is relatively complex. I looked for an example which was both interesting (it solves a real problem) but not to hard to program. Here the example will be explained more carefully with illustrations. This way it will be easier to understand it. The entire code is available in the documentation of the function and at the end of the page. Here we look at it, step by step.

This example aims to segment each tree over an entire catalog and return their positioning (the position of the highest point) and their crown area (convex hull area). Because the package cannot contains dozen of file here we use a single low density file as a catalog. The trees will be poorly segmented because of the low density dataset but this is a proof of concept not a true analyses.

### Build a project

```r
LASfile <- system.file("extdata", "Megaplot.laz", package="lidR")
project = catalog(LASfile)
plot(project)
```

### Set up the setting

For the need of this dummy example the clustering size is 80 m because the catalog is tiny and the buffer is 15 m. A single core is used.

```r
catalog_options(buffer = 15, multicore = 1, tiling_size = 80)
```

The function to be applied needs a shapefile to filter the point cloud. We load this files in the global environment only once.

```r
lake_shp = rgdal::readOGR(folder, "lake_polygons_UTM17")
```
### The function to be applied to each cluster

This function will receive sequentially a point cloud (LAS). It also expect the `SpatialPolygonDataFrame` representing the shapefile.

```r
tree_area = function(las, lake)
{
 # do something with the las object and the shapefile
}
```

### What to do in the function ?

Work in progress