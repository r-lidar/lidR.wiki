> Document updated on April 26th and up-to-date with `lidR v1.5.0`

`lasnormalize` substracts a digital terrain model (DTM) from LiDAR data to normalize the data set. 

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/lasnormalize.png)

## Raster-based normalization

A DTM can be read from external files, such as GeoTiff, or can be computed with the function [[grid_terrain]]. In this case a raster-based normalization is done. Consider the following example:

```r
# Contruct a DTM with a resolution of 1 m
dtm = grid_terrain(lidar, 1, method = "kriging", k = 10L)

# Use the DTM to normalize
lasnormalize(lidar, dtm)
```
## Point-based normalization

The function can also perform a point-based normalization. In this case the terrain is computed at the exact x-y positions of each point without rasterization, and thus there are no additional 'steps' due to discretized terrain. This is what is done in the following example by providing the interpolation method instead of a DTM.

```r
lasnormalize(lidar,  method = "kriging", k = 10L)
```

## Un-normalization

Notice that `lasnormalize` is a [las updater](https://github.com/Jean-Romain/lidR/wiki/las-family) function and returns nothing. The point cloud has been updated in place and the column `Z` now contains normalized values. Also, a new column `Zref` that contains the old `Z` values has been added to store the original elevations. This enables users to un-normalize with the function `lasunnormalize`