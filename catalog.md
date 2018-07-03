> Document updated on April 12th and up-to-date with `lidR v1.5.0`

A `LASCatalog` is an object built upon a `data.frame` that enables the user to deal with several las files (tiles) contained in a folder by loading only the file headers of each las/laz file (see also the [public documentation of las file format](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) for more information). A `LAScatalog` is therefore a representation of a set of las/laz files. Because a computer cannot load all the data at the same time the processing of large areas must be done using `LAScatalog` objects.

`lidR` has several tools that enable the user to apply `lidR` functions and even user-defined functions over wide areas using a `LAScatalog` and optionally use multi-core processing.

# Create a `LAScatalog`

```r
ctg = catalog("<Path to a folder containing las or laz files>")
```

A `LAScatalog` object contains a table with the data read from the headers of all user's las/laz files. Based on these metadata contained in the las files, the `plot` function draws the rectangular hull of each file.

```r
plot(ctg)
```
![](https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/CATALOG/catalog-base-plot.png)

Providing the coordinates reference system with a `proj4` string enables R to display the catalog on an interactive map with pan and zoom. Notice that the coordinated reference system is expected to be read from the files but is often missing or incorrectly stored, or in a format not yet supported by the `rlas` package.

```r
ctg@crs = sp::CRS("+proj=utm +zone=17")
plot(ctg)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/CATALOG/catalog_plot_demo.png)

# Available manipulations

With a `LAScatalog` you can:

* **Select** some files interactively with [[catalog_select]]
* **Extract** ground inventories with [[catalog_queries]] or more generally extract any region of interest (ROI) with [[lasclip]]
* **Apply** seamlessly `grid_*` functions over an entire catalog or some custom user-defined `grid` functions with [[grid_catalog]], and more generally apply any user-defined functions with [catalog_apply](https://github.com/Jean-Romain/lidR/wiki/Apply-user-defined-analyses-over-an-entire-catalog)
* **Reshape** your file with [[catalog_reshape]]

# Processing options

To process an entire catalog `lidR` splits the catalog into many pieces called `clusters`. Clusters are square areas that are loaded sequentially. Each cluster is processed and then the outputs of each cluster are merged to return an R object equivalent to the one the user would get if the entire dataset were loaded and processed into the computer memory. The user has some control on how the clusters are made and processed. Let `ctg` be a `LAScatalog` then:

You can choose to process this catalog using 4 cores. In that case all the `lidR` functions that support a `LAScatalog` as input will take advantage of a multi-threaded process if it makes sense to do so.

```r
cores(ctg) <- 4L
```

You can set the size of the cluster to process wider or narrower clusters. Depending on the point density of your dataset or the complexity of the processing task, it might be smart to reduce or increase the size of the processed cluster either to save computer processing memory or to increase computation speed.

```r
tiling_size(ctg) <- 1000 # a 1 km² clusters
```

Optionally you can override `tiling_size` and force processing of your dataset by file

```r
by_file(ctg) <- TRUE
```

Also, each cluster (whether you used `by_file` or not) can be loaded with a buffer around it. This is very important for some algorithms. If you want to compute continuous results i.e. without discontinuities of side effects at the edges of the clusters or at the edges of the files, you may need to add a buffer around each processed area.

```r
buffer(ctg) <- 50 # 50 m buffer around the loaded data
```

`LAScatalog` has other options you can discover in the documentation.

# Point indexation with lax files

If you have a good understanding of catalogs you may have understood that, whatever the function used, a spatial query is implied. Extract an ROI from a catalog? It implies reading and loading a spatial subset of files. Processing a catalog by clusters? It implies reading and loading spatial subsets of files.

To read a subset of files we must read the full contents of the files and filter (while reading) the points that fall within the ROI to be loaded. This might take time when there are several files involved, especially if these files are big. Thus, significant computation time is dedicated to reading some parts of the files.

This can be drastically improved by indexing the file. `rlas`, the package that drives the I/O of las/laz files, supports lax files. Using lax files along with your las/laz file will **significantly** improve the reading time and thus computation time. Indeed, the reading time is often a non-negligible percentage of the total computation time.

To learn more about lax files:

* https://rapidlasso.com/2012/12/03/lasindex-spatial-indexing-of-lidar-data/
* http://www.cs.unc.edu/~isenburg/laszip/download/lasindex_README.txt
* ?rlas::writelax

Also, `lidR` has a function `catalog_laxindex` (not currently documented and not exported at the time of writing, but it can be accessed with `lidR:::`)







