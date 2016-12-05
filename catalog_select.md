Select tiles from a Catalog interactively

The function `catalog_select` enable the user to select a set of las file from a `Catalog` (see [[catalog]] clicking on the map of the files with the mouse. The selected files turn red on the plot at the end of the selection to ensure accuracy of selection.

````r
selected_tiles = catalog_select(ctg)
````

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog-selected.png)

The variable `selected_tiles` is a `Catalog`. It can be used to read the .las files

````r
lidar = readLAS(selected_tiles)
````