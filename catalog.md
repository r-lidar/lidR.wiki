A `Catalog` is a `data.frame` enabling the user to deal with several las files (tiles) contained in a folder loading only the file headers. The official package documentation in R does not provide runnable example because it requires to provide several las files.  The lidR package provides only one files as an example dataset.

A catalog is the representation of a set of las files. **A computer cannot load all the data at the same time**. A catalog is a simple way to manage all the files sequentially reading only the headers. See the [public documentation of las file format](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) for more information.

# Create a Catalog

````r
ctg = catalog("<Path to a folder containing las or laz files>")
````

A `Catalog` object is a `data.table` with the data read from the headers of all user's las/laz files.

Based on the metadata contained in the las files, the `plot` function draw the rectangular hull of each file.

```r
plot(ctg)
```
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog.png)

Providing the coordinates system with a proj4 string enable to add a google map in the background. It can be either a terrain map, a road-map or a satellite image. **Warning**: This feature is in development and available only in the `maps` branch.

```r
plot(ctg, "+proj=utm +zone=17" )
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog_gmap.png)

# Available manipulations

With a `Catalog` you can:

* Select some files interactively with [[catalog_select]]
* Extract ground inventories with [[catalog_queries]]
* Apply [[grid_metrics]] and other `grid_*` over the entire catalog (since v1.3.0)
* Process all the files in parallel computing with [catalog_apply](https://github.com/Jean-Romain/lidR/wiki/Apply-user-defined-analyse-over-an-entire-catalog)
* Reshape your file with [[catalog_reshape]] (since v1.3.0)
