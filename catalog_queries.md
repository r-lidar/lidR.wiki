Extract a ground inventory

Ground inventory are usually done on circular areas. To make the link between lidar data an ground inventory data users need to extract the lidar data associated with the ground inventory. The function `catalog_queries` enable to extract regions of interest (ROI) from a lidar dataset splitted into several files.

The function `catalog_queries` function expect a `Catalog` object as input as well as the `x` and `y` coordinates of the center of the ROIs and the associated dimensions of the ROIs. The field `roinames` can contain a unique name for each ROI enabling to label the output list.

```r
catalog = Catalog("<Path to a folder containing a set of las or laz files>")

# Get coordinates from an external file
X = runif(30, 690000, 800000)   # X coordinates
Y = runif(30, 5010000, 5020000) # Y coordinates
R = 25                          # Radius of the plots

# Return a List of 30 circular LAS objects of 25 m radius
ground_inventory = catalog %>% catalog_queries(X, Y, R)
```

An internal algorithm will determine which files must be loaded. For those ROI falling between two or more tiles the algorithm is able to detect that and will load the appropriate files to extract automatically every plot.

The circular ROI is not the only available shape. Rectangular ROIs are also possible. Check out the doc.

The function return a list of `LAS` objects.