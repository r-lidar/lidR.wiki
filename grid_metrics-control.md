> Document updated on June 10th 2018 and up-to-date with `lidR v1.5.0`

`grid_metrics` returns a list of cells with the associated metrics. But some cells may fall in water and the algorithm cannot guess that. Some plots are incomplete because they fall at the edge of the file or the edge of a swath, or at the edge of a void area (providers may remove some data), or for other reasons. The algorithm makes cells but it does not control what is in the cells. The user must be able to filter the cells that are not useful. Several possibilities are available.

## Using a basic controller: area

We can add control metrics in the metric function. For example, compute the real spatial extent area of the plot

```r
myMetrics = function(x, y, z, i)
{
  xmax = max(x)
  ymax = max(y)
  xmin = min(x)
  ymin = min(y)
  
  ret = list(
      A       = (xmax - xmin)*(ymax - ymin),
      hmean   = mean(z),
      hmax    = max(z),
      imean   = mean(i)
      )
}

metrics = gridmetrics(lidar, myMetrics(X, Y, Z, Intensity), 10)
```

You can see that some plots have an area which is not 100 m² (10 x 10 m). That means that these plots are probably on the edge of the file or on the edge of the lake. Verification:

```r
plot(metrics, "A")
```
    
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/gridMetrics-A.jpg)

So the metrics must be cleaned:

```r    
metricsCleaned = metrics[A > 100*0.90]
```
    
The real area cannot be exactly 100 m² because the returns are discrete. Here we chose 90% of 100 m².

## Advanced controller: filter from shapefiles

Area control is sometimes not enough. We can classify the data based on geographic information found in shapefiles.

```r
shapefile_dir <- system.file("extdata", package = "lidR")
lake = rgdal::readOGR(shapefile_dir, "lac_ontario_UTM17")
```

We can check if the LiDAR points are in polygons given in the shapefile (here, polygons are lakes) with the function [[lasclassify]].

```r
lasclassify(las, lake, field = "lake")
```

There is a now a new column named `lake`. Each point is classified. `TRUE`: the point is in a lake, `FALSE`: the point is not in a lake. You can filter the points with `lasfilter`.

```r
forest = lasfilter(las, lake == FALSE)
plot(forest)
```

You can also compute the number of points classified as lake in the `grid_metrics` function:

```r
myMetrics = function(x, y, z, i, lake)
{
  xmax = max(x)
  ymax = max(y)
  xmin = min(x)
  ymin = min(y)
  
  ret = list(
      A	      = (xmax - xmin)*(ymax - ymin),
      nlake   = sum(lake),
      hmean   = mean(z),
      hmax    = max(z),
      imean   = mean(i)
      )
}

metrics = grid_metrics(lidar, myMetrics(X, Y, Z, Intensity, lake), 20)

plot(metrics, "nlake")
```
    
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/gridMetrics-nlake.jpg)

And filter the resulting pixels that have no points into a lake and that have a large enough area.

```r
metricsCleaned = metrics[A > 380 & nlake == 0]
plot(metricsCleaned, "hmean")
```
    
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/gridMetrics-hmeanclean.jpg)

## Conclusion

Two options were presented. They are not the only options, and not necessarily the best. You are in control of the your process. `lidR` does not think for you but allows (I hope) to do almost everything you can imagine. This page aims to provide some hints to help the users with the `lidR` internal logic.