> Document updated on June 10th and up-to-date with `lidR v1.5.0`

The `grid_metrics` *the* area based approach function. It makes grid of cells and sequentially applies a user-defined expression on the points that belong in each cells. The internals ensure to apply the user-defined expression in a fast and memory efficient way. The strength of this function is its flexibility. Indeed `grid_metrics` does not compute metrics, `grid_metrics` it maps the user-defined expression.

## Grid one metric

The following code enable to compute the mean height of the returns in each automatically computed 400 square meters cells.

```r
hmean = grid_metrics(las, mean(Z))
plot(hmean)
```
    
 ![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/gridMetrics-mean.jpg)
 

Some functions are already available in the package, for example `entropy` or `vci` or [[stdmetrics]]

```r
entropy = grid_metrics(las, entropy(Z))
vci     = grid_metrics(las, vci(Z, zmax = 40))
metrics = grid_metrics(las .stdmetrics)
```

### Define your own metric function

`grid_metrics` is firstly designed to enable the users to map their own metrics. `lidR` aims to help people to create their own tools. For convenience and performance, predefined metrics are available but are not our first concern. The actual role of `grid_metrics` is to rasterize a point cloud applying any user defined function in each cell.

The following example shows how to build a "grid_metric compatible" function.

```r
myMetrics = function(z, i)
{
  metrics = list(
     zmean   = mean(z),
     imean   = mean(i),
     zwimean = sum(z*i)/sum(i), # Mean elevation weighted by intensities
     zimean  = mean(z*i),       # Mean products of z by intensity
     zsqmean = sqrt(mean(z^2))  # Quadratic mean
   )

   return(metrics)
}

metrics = grid_metrics(las, myMetrics(Z, Intensity), 20)
```
    
The page [common miss usage of grid_metrics](https://github.com/Jean-Romain/lidR/wiki/grid_metrics-errors) provides further details on how to write a proper function. An internal system check the output of the user's function before to run the `grid_metrics` function.

## Quality control for grid_metrics and geographic data

The previous sections showed how to efficiently process a dataset. It returns a list of pixels with the associated metrics. But some pixels can be dummy pixels. Indeed a pixels can be partly or entirely in a lake for example or partly in a missing data area (edge of a file for example) and the algorithm cannot guess that. The algorithm makes cells but it does not control what was in the cells. You can control the quality of cells in two ways:

- [Using quality metrics](https://github.com/Jean-Romain/lidR/wiki/grid_metrics-control)
- [Filtering data based on shapefiles](lasclassify)
