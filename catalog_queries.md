> Document updated on April 12th and up-to-date with `lidR v1.5.0`

It might sometimes be useful to extract a small set of data from a wider region. Extracting plots from a ground inventory, for example. The function `catalog_queries` enables extraction of regions of interest (ROI) from a dataset split into several files.

The function `catalog_queries` expects a `LAScatalog` object (see [[catalog]]) as input as well as the `x` and `y` coordinates of the center of the ROIs and the associated dimensions of the ROIs. The field `roinames` can contain a unique name for each ROI enabling labeling of the output list.

```r
ctg = catalog("<Path to a folder containing a set of las or laz files>")

# Get coordinates from an external file
X = runif(30, 690000, 800000)   # X coordinates
Y = runif(30, 5010000, 5020000) # Y coordinates
R = 25                          # Radius of the plots

# Return a List of 30 circular LAS objects of 25 m radius
ground_inventory = catalog_queries(ctg, X, Y, R)
```

Notice that it does not matter if a ROI falls between two or more files, it is extracted anyway. The circular ROI is not the only available shape. Rectangular ROIs are also possible. Check out the docs. Also, [[lasclip]] functions support extraction from `LAScatalog` too with a wider range of possible geometries such as polygon or shapefile.