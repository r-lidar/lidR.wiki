A `Catalog` is a `data.frame` enabling the user to deal with several las files (tiles) contained in a folder loading only the file headers. The official package documentation in R does not provide runnable example because it requires to provide several las files.  The lidR package provides only one files as an example dataset.

A catalog is the representation of a set of las files. **A computer cannot load all the data at the same time**. A catalog is a simple way to manage all the files sequentially reading only the headers. See the [public documentation of las file format](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) for more information.

# Create a Catalog

````r
ctg = catalog("<Path to a folder containing a set of las or laz files>")
head(ctg)
````

A `Catalog` object is a `data.frame` with the data read from the headers of all user's las/laz files. A column  `filename` is also dedicated to the reference of the files paths.
https://www.amazon.ca/s/ref=nb_sb_ss_c_1_6?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&url=search-alias%3Daps&field-keywords=nintendo+switch&sprefix=ninten%2Caps%2C177&crid=30V7HUWTMG533
Based on the metadata contained in the las files. The plot function draw the rectangular hull of each file.

````r
plot(ctg)
````
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog.png)

# Available manipulations

With a `Catalog` you can:

* Select some files interactively with [[catalog_select]]
* Extract ground inventories with [[catalog_queries]]
* Process all the files in parallel computing with [[catalog_apply]]
