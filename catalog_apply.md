# Process all the file of a Catalog

The function `catalog_apply` enable to analyse all the tiles of a catalog in a parallelized loop. When parallelized, the behaviours of the function is different on Unix (GNU/Linux and Mac) and Windows platform. Read the documentation for technical details.

## Create your own process function

The input of the `catalog_apply` function is a function. This function must be defined by the user and must have a single parameter which is the name of a las or laz file. Then, the user can do whatever he want in this function. Typically, open the las files and process it. The following example is very basic (see also [grid_metrics](grid_metrics.html)).

````r
analyse_tile = function(LASFile)
{
   # Load the data
  lidar = readLAS(LASFile)
    
  # compute my metrics
  metrics = grid_metrics(lidar, 20, myMetrics(X,Y,Z,Intensity,ScanAngle,pulseID))
    
  return(metrics)
}
````
    
Obviously the function can be more complicated. For example it can filter lakes from shapefile (see also [lasclassify](lasclassify)).
The function `myMetrics` must be written by the user too (see also [grid_metrics](grid_metrics.html)).

## Apply this function on the catalog

By default it detects how many core you have. But you can add an optional parameter `mc.core = 3`. For technical reasons explained in the documentation, the code for Unix (GNU/Linux and Mac) users differ from those for Windows users. Note that code for Windows works for both platform but not the opposite. Read the documentation carefully.

#### Unix

````r
output = project %>% catalog_apply(analyse_tile)
````

#### Windows

In windows mode, the child process cannot access to a shared memory. So, users must export their object themselves. Read the documentation carefully.

````r
export = c("readLAS", "grid_metrics", "myMetrics")
output = project %>% catalog_apply(analyse_tile, varlist = export)
````