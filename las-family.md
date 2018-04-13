There are several families of functions in `lidR`. One of them is the `las` family that requires few words about it. The las family contains all the functions call `las*` such as `lasclip`, `lasfilter`, `lasclassify` and so on. They share in common one important thing: they all return or update `LAS` objects i.e. point clouds. However we can distinguish to sub families: las filters and las updaters.

## las filters

las filters are functions that start by `lasfilter` or `lasclip`. They share in common that they all return `LAS` objects as a subset of the original one. They are useful but also not memory optimized. If you do that:

```r
las1 = readLAS(...)
las2 = lasfilter(las1, Z > 5)
```

You have one point cloud loaded into the RAM (`las1`) and also a second one, which is a subset of the first one, that is loaded **in addition** of the first one. If your dataset is big and/or you run a computer with few RAM memory this may lead to troubles. The obvious solution is the following:


```r
las = readLAS(...)
las = lasfilter(las, Z > 5)
```

This way you do not load two datasets, the old one is erased. But is it? It is probably not as true as you may believe. Memory management in R is a big topic. In short you are right but not entirely and doing this recurrently may, for big dataset, may lead to memory trouble.

As a conclusion, las filters return a subset of the original data. The output have fewer points than the original dataset pass in input. They are not memory optimized due to R internal behaviors regarding memory management. You can use them safely but if you manipulate large amount of data you must consider the memory usage on your computer.

## las updaters

las updaters are functions that start by `las` but not `lasfilter` or `lasclip`. They share in common that they return nothing (`NULL`). They update the original point cloud in place (by side effect) without creating any copy. They are therefore memory optimized even for big datasets. This is a very common practice in many low level language such as `C`or `C++` but not in `R` because this kind of thing does no exist in pure `R` and are very not in the common practices. This is why some `lidR` user are sometime confused. The [[lasclassify]] function, for example, is a las updater.

```r
LASfile <- system.file("extdata", "Megaplot.laz", package="lidR")
shapefile_dir <- system.file("extdata", package = "lidR")

las = readLAS(LASfile)
lakes = rgdal::readOGR(shapefile_dir, "lake_polygons_UTM17")

lasclassify(las, lakes, "inlakes")
```

We do not need to write `las2 = lasclassify(las, ...)`. The `las` variable is updated `in place` without re-affectation and have a new column called `inlake`. And `las2` contains `NULL`.

As a conclusion, las updaters return nothing. They correspond to function which, if their behavior was to return something, they would return a point cloud with the same number of point than the original one. `lidR` efficiently manage this kind of behavior to be memory optimized considering that lidar datasets may be big and that `R` is inefficient at memory management.  You can use them safely but you must be careful because of the side effect that is not common for regular `R` users.