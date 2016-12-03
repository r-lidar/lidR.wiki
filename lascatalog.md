A `Catalog` is a `data.frame` enabling the user to deal with several las files (tiles) contained in a folder loading only the file headers. The official package documentation in R does not provide runnable example because it requires to provide several las files.  The lidR package provides only one files as an example dataset.

A catalog is the representation of a set of las files. **A computer cannot load all the data at thet same time**. A catalog is a simple way to manage all the files sequentially reading only the headers. See the [public documentation of las file format](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) for more information.

# Create a Catalog

````r
catalog = lascatalog("<Path to a folder containing a set of las or laz files>")
head(catalog)
````

A `Catalog` object is a `data.frame` with the data read from the headers of all user's las/laz files. A column  `filename` is also dedicated to the reference of the files path.

# Plot a Catalog

Based on the metadata contained in the las file. The plot function draw the rectangular hull of each files.

````r
plot(catalog)
````
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog.png)

# Select tiles from a Catalog interactively

The function `catalog_select`enable the user to select a set of las file from a Catalog clicking on the map of the file with the mouse. The selected files turn red on the plot at the end of the selection to ensure accuracy of selection.

````r
selected_tiles = catalog_select(catalog)
````

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog-selected.png)

The object `selected_tiles` is a `Catalog`. It can be use to read the .las files


````r
lidar = readLAS(selected_tiles)
````