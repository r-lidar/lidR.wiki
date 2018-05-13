> Document updated on April 12th and up-to-date with `lidR v1.5.0`

> **Warning**: although this function exists, works and can be used, there are very few cases for which it is actually useful. `LAScatalog` (see [[catalog]]) and internal `lidR` tools are expected to perform computations on a catalog in a way that *almost never* implies reshaping the existing dataset. So please think twice when using this function. You may have missed other interesting and useful features from the package.

Splits the file(s) of a catalog into several output files larger or smaller than original ones. First we build a catalog from the original folder.

```r
ctg = catalog("/path/to/lidar/dataset")
plot(ctg)
```

 ![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalogretile.png)

Then we split this catalog into smaller tiles (e.g. 500 by 500 meters). Here the output folder is `/path/to/lidar/new_dataset` and the output files will be named using the `prefix` string with a number automatically added. Here the new files will be named `tile_1.las`, `tiles_2.las`, `tiles_3.las`, and so on.

```r
new_ctg = catalog(ctg, 500, "/path/to/lidar/new_dataset", "tile_")
```

Before implementing the process, the function displays how the catalog will be re-tiled and asks the user if the new pattern is OK.

 ![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catlogretiledproposal.png)

```
This is how the catalog will be reshaped. Do you want to continue?
1: yes
2: no

Selection:
```

Then the reshaping begins using multicore process. Multicore process parameters, as well as other catalog parameters, can be set using the catalog processing options (see [[catalog]]). The function `catalog_reshape` returns a new `LAScatalog`.

```
plot(new_ctg)
```

 ![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalogretiled.png)