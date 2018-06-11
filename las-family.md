> Document created on April 12th and up-to-date with `lidR v1.5.0`

There are several families of functions in `lidR`. One of them is the `las` family that requires some comments. The las family contains all the functions called, `las*` such as `lasclip`, `lasfilter`, `lasclassify`, and so on. They share in common one important thing: they all return or update `LAS` objects i.e. point clouds. However, we can distinguish two sub-families: las filters and las updaters.

## las filters

las filters are functions that start with `lasfilter` or `lasclip`. They share in common that they all return `LAS` objects as subsets of the original one. They are useful but also not memory optimized. If you do this:

```r
las1 = readLAS(...)
las2 = lasfilter(las1, Z > 5)
```

You have one point cloud loaded into the RAM (`las1`) and also a second one, which is a subset of the first one, that is loaded **in addition** to the first one. If your dataset is big and/or your computer has small RAM memory this may lead to problems. The obvious solution is the following:


```r
las = readLAS(...)
las = lasfilter(las, Z > 5)
```

This way you do not load two datasets, since the old one is erased. But is it? It is probably not as true as you may believe. Memory management in R is a big topic. In short you are right, but not entirely, and doing this recurrently for big datasets may lead to memory issues.

In conclusion, las filters return a subset of the original data. The output has fewer points than the original dataset passed in input. They are not memory optimized due to R internal behavior regarding memory management. You can use them safely but if you manipulate large quantities of data you must consider your computer's memory usage.

## las updaters

las updaters are functions that start with `las`, excluding `lasfilter` or `lasclip`. They share in common that they return nothing (`NULL`). They update the original point cloud in place without creating a copy. They are therefore memory optimized even for big datasets. This is a very common practice in many low-level languages, such as `C`or `C++`, but not in `R` because this kind of thing does not exist in pure `R`. This is why some `lidR` users are sometimes confused. The [[lasclassify]] function, for example, is a las updater.

```r
LASfile <- system.file("extdata", "Megaplot.laz", package="lidR")
shapefile_dir <- system.file("extdata", package = "lidR")

las = readLAS(LASfile)
lakes = rgdal::readOGR(shapefile_dir, "lake_polygons_UTM17")

lasclassify(las, lakes, "inlakes")
```

We do not need to write `las2 = lasclassify(las, ...)`. The `las` variable is updated `in place` and has a new column called `inlake`. Now `las2` contains `NULL`.

In conclusion, las updaters return nothing. They correspond to functions which, if their behavior was to return something, they would return a point cloud with the same number of points as the original one. `lidR` efficiently manages this kind of behavior to be memory optimized, considering that LiDAR datasets may be big and that memory management in `R` is inefficient. You can use them safely but you must be careful because of the 'side-effect' that is not common for regular `R` users.