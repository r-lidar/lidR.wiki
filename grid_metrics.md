The `grid_metrics` function makes rasters (cells) and enables computation of one or more metrics for each cell.
The size of the cells is given by the parameter `res` (for resolution). The cell area is the square of the resolution. The desired metric is given by an expression in the parameter `func`. The `grid_metrics` function returns a `lasmetrics` object.

## Grid one metric

The following code enable to compute the mean height of the returns in each automatically computed 400 square meters cells.

```r
hmean = lidar %>% grid_metrics(mean(Z))
plot(hmean)
```
    
 ![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/gridMetrics-mean.jpg)
 
Several functions provided by the package correspond to a `grid_metrics` alias such as [[grid_canopy]] in its basic form or [[grid_density]].

Some functions are already available in the package, for example `entropy` or `vci` or [[stdmetrics]]

```r
entropy = lidar %>% grid_metrics(entropy(Z))
vci     = lidar %>% grid_metrics(vci(Z, zmax = 40))
metrics = lidar %>% grid_metrics(.stdmetrics)
 ```
 
The user can/must use its own functions to ma its own metrics

## Grid multiple metrics

When we want to compute several metrics we would like to compute each metric at the same time. We can use `grid_metrics` with a function which return several values in a labelled `list`:

### Define your own metric function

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
```
    
The about page [common miss usage of grid_metrics](https://github.com/Jean-Romain/lidR/wiki/grid_metrics-errors) provides further details on how to write a proper function. An internal system check the output of the user's function before to run the `grid_metrics` function.

### Use your own function in grid_metrics

```r
metrics = grid_metrics(lidar, myMetrics(Z, Intensity), 20)
plot(metrics, "zwimean")
```

## split flightline option

`grid_metrics` allows for an optional parameter named `splitlines`. You can set this parameter to `TRUE`. In this case, the algorithm will compute the metrics on each flightline individually. In this case in the overlaps, for example, you will have the same raster twice.

```r
metrics = grid_metrics(lidar, myMetrics(Z, Intensity), res = 20, splitlines = TRUE)
```

## Quality control for grid_metrics and geographic data

The previous sections showed how to efficiently process a dataset. It returns a list of pixels with the associated metrics. But some pixels can be dummy pixels. Indeed a pixels can be partly or entirely in a lake for example or partly in a missing data area (edge of a file for example) and the algorithm cannot guess that. The algorithm makes cells but it does not control what was in the cells. You can control the quality of cells in two ways:

- [Using quality metrics](https://github.com/Jean-Romain/lidR/wiki/grid_metrics-control)
- [Filtering data based on shapefiles](lasclassify)
