> Document updated on April 12th and up-to-date with `lidR v1.5.0`

The function `catalog_apply` allows users to analyze all the tiles of a [[catalog]] with a user-defined function in a parallelized loop and in a continuous way (i.e. with no edge effects between tiles). This page explains, step-by-step, how to apply a user-defined routine over an entire catalog based on the example given in the documentation enhanced with illustrations.

The following illustration is our guideline:

![illustration of catalog apply](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog_apply.png)

The inputs of `catalog_apply` are a `LAScatalog` and a user-defined function. This function must respect a simple template: its first argument must be a `LAS` object. There are no constraints on the other arguments. The internal routine takes care of feeding the user's function with sub-parts of the catalog (called clusters, see [[catalog]]). Then, users are free to do whatever they want in the function with the `LAS` objects provided sequentially by the internal routine. 

## Illustrated example from the documentation

I looked for an example which was both interesting (it solves a real problem) and relatively simple to program. The example in the documentation is simple, yet complex enough to be a useful example.

In this example we will segment each tree over an entire catalog and return both tree positioning (the position of the highest point) and tree crown area (convex hull area).

### Build a project

Our forest is supposed to be too large to be loaded into the RAM. So to process it entirely we use a `LAScatalog`.

```r
project <- catalog("path/to/dataset")
plot(project)
```

With catalog process options we can use the settings to control how the catalog will be processed (see`Figure a`). Here clustering size is 500 m with a 30 m buffer. Two cores will be used.

```r
buffer(project) <- 30
cores(project) <- 2L
tiling_size(project) <-500
```

Then the entire dataset will be virtually and automatically split into sub-parts, or clusters (`Figure a`), and each cluster will be processed sequentially embedding a buffered area around it.

### Basic function to be applied to each cluster

The function to be applied to each cluster will receive a `LAS` object containing the point cloud. `Figure b` focuses on cluster (5). We want to segment trees with `lastrees()` and then compute metrics for each tree with `tree_metrics()`. So the user-defined function is the following:

```r
myAnalyze <- function(las) 
{
 lastrees(las, algorithm = "li2012")
 metrics = tree_metrics(las, myMetrics(X, Y, Z))
 return(metrics)
}
```

We also need to define `myMetrics()`. This function returns the position of the highest point of each tree and the area of the convex hull:

```r
myMetrics <- function(x, y, z) 
{
  i = which.max(z)

  out = list(
    xcenter = x[i],
    ycenter = y[i],
    tarea   = area(x,y)
  )

  return(out)
}
```

To finish we apply the function over the entire catalog. I use the option `select = "xyz"` from `readLAS()`, this way the intensities, the scan angle, the return numbers and so on are not loaded. We save a lot of memory and we can therefore use more cores :smile:

```r
output <- catalog_apply(project, myAnalyze, select = "xyz")
output <- data.table::rbindlist(output)
```
It seems very simple. But is it? We stopped at `Figure b` and there is still `Figures c-e`

### Take care of the buffer

Each cluster was loaded with a buffer. It means that in the buffered area, the trees were counted at least twice due to neighboring clusters that overlap each other. Also, some of the segmented trees are only "half trees" belonging on the edges. This is a big issue. `catalog_apply` cannot manage the problem for you because it allows users to apply any function, therefore the way to deal with this problem is specific to each user. Here is an example of how to deal with this problem for this specific example.

`Figure c` shows you how the buffer is built. Each point has a buffer value and the pattern is plotted on the figure. First we want to remove trees that do not belong in our region of interest (`Figure d`). Those trees are easy to identify. None of the points has a buffer value of 0. We also want to remove trees which belong (at least partially) in the buffered regions 3 and 4. They are easy to identify as the maximum value of the buffer is 3 or 4. To finish we want to keep those which belong in buffer section 1 and 2. They are easy to identify with the same approach.

This way we ensure that when the function processes neighboring clusters there will be no overlap between the results. To do so we will compute two additional metrics for each tree - the maximum buffer and the minimum buffer:

```r
myMetrics <- function(x, y, z, buffer) {
  i = which.max(z)
  
  out = list(
    xcenter = x[i],
    ycenter = y[i],
    tarea   =  area(x,y),
    minbuff = min(buffer),
    maxbuff = max(buffer)
  )

  return(out)
}
```

And in `myAnalyze()` you can filter the trees. The output of `tree_metrics` is a `data.table` so I use the `data.table` syntax (if you don't know `data.table` you can use `data.frame` tools but I really recommend learning `data.table`):

```r
myAnalyze <- function(las) 
{
  lastrees(las, algorithm = "li2012")
  metrics = tree_metrics(las, myMetrics(X, Y, Z, buffer)).
  metrics = metrics[minbuff == 0 & maxbuff <= 2]
  metrics[, c("minbuff","maxbuff") := NULL] # These metrics are no longer useful
  return(metrics)
}
```

Now the analysis is complete. We can run it through the catalog:

```r
output <- catalog_apply(project, myAnalyze, select = "xyz")
output <- data.table::rbindlist(output)
```

### Conclusion

```r

myMetrics <- function(x, y, z, buffer) {
  i = which.max(z)
  
  out = list(
    xcenter = x[i],
    ycenter = y[i],
    tarea   = area(x,y),
    minbuff = min(buffer),
    maxbuff = max(buffer)
  )

  return(out)
}

myAnalyze <- function(las) 
{
  lastrees(las, algorithm = "li2012")
  metrics = tree_metrics(las, myMetrics(X, Y, Z, buffer)).
  metrics = metrics[minbuff == 0 & maxbuff <= 2]
  metrics[, c("minbuff","maxbuff") := NULL] # These metrics are no longer useful
  return(metrics)
}

project <- catalog("path/to/dataset")
buffer(project) <- 30
cores(project) <- 2L
tiling_size(project) <-500

output <- catalog_apply(project, myAnalyze, select = "xyz")
output <- data.table::rbindlist(output)
```