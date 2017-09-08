# Apply user-defined analyse over an entire catalog

The function `catalog_apply` enable to analyze with a user-defined function all the tiles of a [[catalog]] in a parallelized loop and a continuous way (no edge effects between tiles). This page explain, step by step, how to apply a user define routine over an entire catalog based on the example given in the documentation enhanced by illustrations.

The inputs of `catalog_apply` are a `Catalog` and a user defined function. This function must respect a simple template: its first argument must expect a `LAS` object. Other are free. The internal routine take care of feeding the user's function with sub-parts of the catalog (called clusters). Then, the user can do whatever he want in his function with the `LAS` objects provided sequentially by the internal routine. 

## Illustrated example from the documentation

The example in the documentation is relatively complex. I looked for an example which was both interesting (it solves a real problem) but simple to program.

In this example we will segment each tree over an entire catalog and return their positioning (the position of the highest point) and their crown area (convex hull area).

The following illustration is our guideline:

![illustration of catalog apply](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalog_apply.png)

### Build a project

Our forest is supposed to be too large to be loaded into the RAM. So to process it entirely we use a `Catalog`.

```r
project <- catalog("path/to/dataset")
plot(project)
```

With `catalog_options()` we can set some settings to control how the catalog will be processed. This is the `figure a`. Here clustering size is 500 m with a buffer is 30 m. Two cores will be used.

```r
catalog_options(buffer = 30, multicore = 2, tiling_size = 500)
```

Then the entire dataset will be virtually and automatically split in sub-parts so called clusters (`figure a`) and each cluster will be process sequentially embedding a buffered area around it.

### Basic function to be applied to each cluster

The function to be applied to each cluster will receive a LAS object containing the point cloud. The `figure b` focuses on cluster (5). We want to segment trees with `lastrees()` and then compute metrics for each trees with `tree_metrics()`. So the user-defined function is the following:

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
    area = lidR:::area(x,y)
  )

  return(out)
}
```

To finish we apply the function over the entire catalog. I use the option `select = "xyz"` from `readLAS()`, this way the intensities, the scan angle, the return numbers and so on are not loaded. We save a lot of memory and we can therefore use more cores :smile:

```r
output <- catalog_apply(project, myAnalyze, select = "xyz")
output <- data.table::rbindlist(output)
```
It is very simple. But is it? We stopped at `figure b` and there is still `figures c-e`

### Take care of the buffer

Each cluster was loaded with a buffer. It means that in the buffered area, the trees were counted at least twice due to neighboring clusters. Some of the trees are only "half trees" belonging on the edges. This is a big issue. `catalog_apply` cannot manage the problem for you because it enables to apply any function and therefore the way to deal with this problem is specific to each user. Here an example of how to deal with this problem for this specific example.

`Figure c` show you how the buffer is built. Each point have a buffer value and the pattern is plotted on the figure. First we want to remove each tree which do not belong at all in our region of interest (`figure d`). Those trees are easy to identify. None of the point have a buffer value of 0. We also want to remove trees which belong (at least partially) in the buffered region 3 and 4. They are easy to identify the maximum value of the buffer is 3 or 4. To finish we want to keep those which belong in buffer section 1 and 2. They are easy to identify with the same approach.

This way we ensure that when the function will process neighboring clusters there will be no overlap between the results. To do so we will compute two extra metrics for each tree. The maximum buffer and the minimum buffer:

```r
myMetrics <- function(x, y, z, buffer) {
  i = which.max(z)
  
  out = list(
    xcenter = x[i],
    ycenter = y[i],
    area = lidR:::area(x,y),
    minbuff = min(buffer),
    maxbuff = max(buffer)
  )

  return(out)
}
```

And in `myAnalyze()` you can filter the trees. The output of `tree_metrics` is a `data.table` so I use the `data.table` syntax (if you don't know `data.table` you can use `data.frame` tools but I really recommend to learn `data.table`):

```r
myAnalyze = function(las) 
{
  lastrees(las, algorithm = "li2012")
  metrics = tree_metrics(las, myMetrics(X, Y, Z, buffer)).
  metrics = metrics[minbuff == 0 & maxbuff <= 2]
  metrics[, c("minbuff","maxbuff") := NULL] # These metrics are no longer useful
  return(metrics)
}
```

Now the analyses is completed. We can run it trough the catalog:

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
    area = lidR:::area(x,y),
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

catalog_options(buffer = 30, multicore = 2, tiling_size = 50)

output <- catalog_apply(project, myAnalyze, select = "xyz")
output <- data.table::rbindlist(output)
```

### Extra stuff

It took me a while to be sure it works fine in each case and that no tree will be counted twice or not counted at all. So I took a pen and a sheet of paper and made a strong mathematical demonstration :smile::

![proof](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/proof_buffer.jpg)
