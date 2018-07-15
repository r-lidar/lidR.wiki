The `lidR` package is not designed or intended to be an operational tool like `LAStools` (for example). Rather,`lidR` is designed as a "tool maker" that deploys some internal tools that can be used to apply, at broader scales, what the user has built on small development point-clouds (see [catalog_apply](https://github.com/Jean-Romain/lidR/wiki/Apply-user-defined-analyses-over-an-entire-catalog)). Thus, `lidR` is designed mainly for researchers i.e. as a tool to try/test/explore, rather than for practitioners (who are of course welcome to use it!).

Recently somebody asked me where they could find the functions for removing noise from a point cloud, i.e. outlier points. This struck me as a great example to describe in more detail what I mean by "tools maker" and "designed to try/test/explore". Indeed, `lidR` does not (currently) have any tool to filter noise. The main reason is that I have not yet found a single peer-reviewed publication that describes a noise filtering method. However, users may write their own simple methods based on the existing `lidR` tools, and this generally can be achieved in no more than 10 lines of code.

The following code demonstrates how to write your own `lasfilternoise` functions based on the available `lidR` tools. These examples should not be considered as reference methods for filtering noise, but as examples to aid understanding of the logic behind the `lidR` design. We will 'de-noise' a given `las` file by building different `lasfilternoise` functions:

```r
las = readLAS("file.las")
las = lasfilternoise(las, ...)
writeLAS(las, "denoised-file.las")
```
# Methods

## Basic de-noise function

The most basic way to de-noise your point-cloud is to remove points above a given threshold. While this method only allows for removal of very large outliers, it is also extremely simple. If your dataset is normalized, we can just use `lasfilter` to remove points above a threshold.

```r
lasfilternoise = function(las, threshold)
{
  return(lasfilter(las, Z < threshold))
}
```

When your dataset is not normalized, and you do not want to normalize it for whatever reason, one can take advantage of `lasunormalize`.

```r
lasfilternoise = function(las, threshold)
{
  lasnormalize(las, "delaunay")
  las2 = lasfilter(las, Z < threshold))
  lasunormalize(las2)
  lasunormalize(las) # remove side-effect
  return(las2)
}
```

To understand the side-effect see also [[las family]]

## Simple statistic outlier removal

A simple way to detect outliers is to measure the, let's say, 95th percentile of height in different pixels (area-based approach) and then in each pixel remove the points that are above the 95th percentile plus, let's say, 20%. This can easily be built in `lidR` using `grid_metrics`, `lasclassify` and `lasfilter`, and should work either on normalized or raw point clouds

```r
lasfilternoise = function(las, sensitivity, res)
{
  p95 = grid_metrics(las, quantile(Z, probs = 0.95), res)
  p95 = as.raster(p95)
  lasclassify(las, p95, "p95")
  las2 = lasfilter(las, Z < p95*sensitivity)
  las@data[, p95 := NULL] # remove side-effect again
  return(las2)
}
```

Again, the question relating to the side-effect is a little bit technical and has to do with memory optimization in `lidR`. If you are not comfortable with that you can read the `data.table` part of the reference documentation and [[las family]]. If it is still unclear, just copy/paste it or skip it in these specific cases.

## Fit a smooth digital surface model

In the same fashion, one may compute a digital surface model, smooth it using the `raster` package, and remove points above this DSM plus a tolerance.

```r
lasfilternoise = function(las, tolerance, res)
{
   dsm = grid_canopy(las, res)

   # smooth DSM
   dsm = as.raster(dsm)
   kernel = matrix(1,3,3)
   dsm = raster::focal(dsm, w = kernel, fun = median, na.rm = TRUE)

   lasclassify(las, dsm, "Zdsm")
   las2 = lasfilter(las, Z < Zdsm + tolerance)
   las@data[, Zdsm := NULL] # remove side-effect

   return(las2)
}
```

While I cannot recommend these methods because they are not supported by peer-reviewed literature, they are simple and technically functional and can be taken has proof-of-concept.

# Apply over a `LAScatalog`

`lidR` has a function `catalog_apply` that allows users to apply any function over an entire catalog. Here we will apply our custom `lasfilternoise` function over an entire point cloud.

```r
lasfilternoise = function(las, sensitivity, res)
{
  p95 = grid_metrics(las, quantile(Z, probs = 0.95), res)
  p95 = as.raster(p95)
  lasclassify(las, p95, "p95")
  las2 = lasfilter(las, Z < p95*sensitivity)
  las@data[, p95 := NULL] # remove side-effect again
  return(las2)
}

denoise = function(las)
{
  las = lasfilternoise(las, 1.2, 20)
  las = lasfilter(las, buffer == 0)
  
  # need to generate a filename because it is not done automatically 
  # will make filename such as denoised_352344_5345987.las
  filename = paste0("denoised_", round(las@header$`Min_X`), "_", round(las@header$`Min_Y`), ".las")

  writeLAS(las, filename)
  return(NULL)
}

ctg = catalog("path/to/folder")
buffer(ctg) = 20
by_file(ctg) = TRUE
cores(ctg) = 2

catalog_apply(ctg, denoise)
```

# Conclusion

As you can see users can build their own simple functions and de-noise the whole dataset. Obviously it is not as straightforward as implementing a function `catalog_denoise(ctg)`, and in any case, this is not the goal of `lidR`. For EUR 2000-5000/year one can use `lasnoise` from LAStools that is made for extremely efficient country-wide data processing. For free you can develop your own ideas and apply them for testing if they are good ideas :wink:. This last point is fundamental for the understanding of `lidR`. The `lidR` package is not an operational tool but a development tool, and this idea does not apply only to the example of de-noising, which only provided the pretext to write this page. This is the overall approach in `lidR` even if it also contains some ready-to-use production tools.
