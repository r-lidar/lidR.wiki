> Document updated on April 12th and up-to-date with `lidR v1.4.0`

The function `catalog_select` enables the user to select a set of las file from a `LAScatalog` (see [[catalog]]) by clicking on a map of the files with the mouse. The selected files turn blue (red in older versions) on the plot to ensure the accuracy of selection. This feature allows manual sub-setting of a catalog to make tests on smaller datasets, for example. Note that if the catalog has a coordinate reference system (CRS, see [[catalog]]) the selection is easier with pan and zoom options and a map of the region displayed under the tiles.

````r
selected_tiles = catalog_select(ctg)
````

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog-selected.png)

The variable `selected_tiles` is a `LAScatalog`. It can, for example, be used to read the las/las files if the remaining dataset is not too big. This is a feature kept 'under the radar' but `readLAS` can read and load a `LAScatalog`.

````r
lidar = readLAS(selected_tiles)
````