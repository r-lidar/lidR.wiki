> Document updated on June 10th 2018 and up-to-date with `lidR v1.5.0`

`grid_metrics` is *the* area-based approach function. It makes a grid and sequentially applies a user-defined expression on the points that belong in each cell. The internals ensure application of the user-defined expression in a fast and memory efficient way. The strength of this function is its flexibility. Indeed `grid_metrics` does not compute metrics, `grid_metrics` **maps** a user-defined expression.

## Grid a single metric

The following code enables users to compute the mean height of the returns in each automatically computed 400 square meter cells. `mean(Z)`is not a predefined metric but a user-defined expression. One could have written a longer expression such as `2.5*mean(Z) + 0.25* quantile(Z, probs = 0.95) + log(mean(Intensity))` to map the resource based on a statistical model and that would have worked too.

```r
hmean = grid_metrics(las, mean(Z))
plot(hmean)
```
  
<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/gridMetrics-mean.jpg" width="700px" />
 
## Grid several metrics

The user-defined expression is expected to return a labeled `list` of scalars. Thus one can map several metrics at once. For example the maximum height and the mean height.

```r
metrics = grid_metrics(las, list(hmean = mean(Z), hmax = max(Z)))
plot(metrics)
```
![](https://imgur.com/nhRcx83.png)

## Define your own metric function

`grid_metrics` is firstly designed to enable users to map their own metrics. `lidR` aims to help the community to create their own tools. For convenience and performance, predefined metrics are available (see [[stdmetrics]]) but are not our first concern. The actual role of `grid_metrics` is to rasterize a point cloud applying any user defined function in each cell.

The following example shows how to build a "grid_metrics compatible" function.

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
    
The page [common misusage of grid_metrics](https://github.com/Jean-Romain/lidR/wiki/grid_metrics-errors) provides further details on how to write a proper function. An internal system checks the output of the user's function before running the `grid_metrics` function.

## Quality control for grid_metrics and geographic data

The previous sections showed how to efficiently process a dataset. It returns a list of pixels with the associated metrics. But some pixels can be dummy pixels. For example a pixel can be partly or entirely in a lake or partly in a missing data area (edge of a file for example) and the algorithm cannot guess that. The algorithm makes cells but it does not control what was in the cells. You can control the quality of cells in two ways:

- [Using quality metrics](https://github.com/Jean-Romain/lidR/wiki/grid_metrics-control)
- [Filtering data based on shapefiles](lasclassify)
