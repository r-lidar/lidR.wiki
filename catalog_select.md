Select tiles from a `LAScatalog` interactively

> Document updated on April 12th and up-to-date with `lidR v1.4.0`

The function `catalog_select` enable the user to select a set of las file from a `LAScatalog` (see [[catalog]]) clicking on the map of the files with the mouse. The selected files turn blue (in older version in red) on the plot to ensure the accuracy of selection. This feature allows to manually subset a catalog to make tests on smaller dataset for example. Note that if the catalog have a coordinate reference system (CRS, see [[catalog]]) the selection is easier with pan and zoom options and a map of the region displayed under the tiles.

````r
selected_tiles = catalog_select(ctg)
````

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog-selected.png)

The variable `selected_tiles` is a `LAScatalog`. It can, for example, be used to read the las/las files if the remaining dataset is not too big. This a feature keep under the radar but `readLAS` can read and load a `LAScatalog`.

````r
lidar = readLAS(selected_tiles)
````