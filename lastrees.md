> Document created on May 8th and up-to-date with `lidR v1.5.0`

> You may also be interested in: [Tree segmentation from A to Z](https://github.com/Jean-Romain/lidR/wiki/Tree-segmentation-from-A-to-Z)


`lastrees` is a wrapper around several `lastrees_*` functions that each implement an algorithm from the peer-reviewed literature. Too often published paper describes a 'novel' algorithm but there is no source code to accompany the paper or not even a computer program enabling users and research teams to take advantage of, or criticize these methods. In `lidR` we are trying to make these methods available in an easy and ready to use way.

All the algorithms in `lidR` that reference a published paper are built from scratch from the text that described the method, if possible without any modifications. *if possible* means that sometimes the papers do not describe all the steps properly so we have been forced to make some guesses. It can also mean that some very obvious issues were found and we added a small amount of 'sugar' to fix it. In the latter case this is explained in the official documentation. Lastly, sometimes we just cannot implement the exact method described and we have to make some adaptations. Again, this is documented in the package.

There are two types of algorithms in `lidR`: (i) algorithms that process images of the canopy i.e. digital models of canopy and (ii) algorithms that process point clouds. We start with the last one.

# Point cloud-based algorithms

`lastrees` is always a [las updater](https://github.com/Jean-Romain/lidR/wiki/las-family) function that returns nothing but adds a new column in the original point cloud with the ID of each tree. Indeed with point cloud-based algorithms there is usually nothing special to return since no intermediate data were used, such as a canopy height model for example.

```r
# Load the data
LASfile <- system.file("extdata", "MixedConifer.laz", package="lidR")
las = readLAS(LASfile, select = "xyz", filter = "-drop_z_below 0")

# Li el al (2012) returns nothing
lastrees_li2(las)

# The original 'las' object has a new column 'treeID'
col = pastel.colors(200)
plot(las, color = "treeID", colorPalette = col)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/master/readme.img/rotating-treeseg.gif)

Then the user is free to process this new information with other `lidR` tools, such as `tree_metrics, `lasfilter`, and so on. `lidR` never tells you what to do it only enables the users to apply some algorithms and treatments.

At the time of writing this Wiki page the Li et al. (2012) algorithm is the only available point cloud-based method, but we currently have other methods in the pipeline that will be released later. Maybe by the time you are reading this page `lidR` already has more methods.

# CHM-based algorithms

CHM-based algorithms need to compute a canopy height model first. These methods are *image processing* methods. So internally an image of the canopy is processed rather than a point cloud. However, the `lidR` package is oriented towards point cloud manipulations, not to `RasterLayer` manipulations. This is why, even with CHM-based algorithms, the point cloud is always updated and nothing is returned.

```r
# Load the data
LASfile <- system.file("extdata", "MixedConifer.laz", package="lidR")
las = readLAS(LASfile, select = "xyz", filter = "-drop_z_below 0")

# Compute and smooth a CHM
chm = grid_canopy(las, res = 0.5, subcircle = 0.3)
chm = as.raster(chm)
kernel = matrix(1,3,3)
chm = raster::focal(chm, w = kernel, fun = mean, na.rm = TRUE)

# Detect tree tops
ttops = tree_detection(chm, 5, 2)

# Segment the trees based on the CHM.
lastrees_dalponte(las, chm, ttops)

# The point cloud has been updated
col = pastel.colors(200)
plot(las, color = "treeID", colorPalette = col)
```

This is usually confusing for users because in the following line `lastrees_dalponte(las, chm, ttops)` we don't actually needs to provide the point cloud (`las`). The truth is that `lidR`is designed like that for reasons of consistency. Both point cloud- and CHM-based methods return the same kind of output.

But one can have a CHM but no associated point cloud. Or one may want to get the image of the segmentation. People who want to work with `RasterLayer` objects can omit the `las` parameter and write

```r
# In this case crown is a RasterLayer
crown = lastrees_dalponte(chm = chm, treetops = ttops)
```
And for those who want a `RasterLayer` as *extra* output you can use `extra`

```r
crown = lastrees_dalponte(las, chm, ttops, extra = TRUE)
raster::plot(crown, col = pastel.colors(150))
```
![crown](https://user-images.githubusercontent.com/3872279/39778311-f2423152-52d3-11e8-947f-b24e0a64eb5e.png)

In cases where users would prefer to deal with `RasterLayer`, then `lidR` cannot do anything for you at this stage. As said previously, `lidR` mainly focuses on point cloud computations. There are already many methods and tools to deal with rasters that are much better than what we could create in `lidR`.
