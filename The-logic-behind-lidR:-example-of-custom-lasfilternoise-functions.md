The `lidR` package has never been designed as an operational tool such as `LAStools` (for example). `lidR` is designed as a tools maker with some internal tools that can be used to apply , at broader scale, what the user built on small  development point-clouds (see [catalog_apply](https://github.com/Jean-Romain/lidR/wiki/Apply-user-defined-analyses-over-an-entire-catalog)). Thus, `lidR` is designed for researcher mainly not for practitioners (even if they can use it of course!).

Recently somebody asked me where were the functions for removing noise from a point cloud, i.e. outliers points. I found that it was a great example to describe what I mean by "tools maker" and "designed to try/test/explore". Indeed `lidR` does not have (currently) any tool to filter noise. The main reason is that I did not found yet any peer-reviewed publication that describes a noise filter method. However one may write its own simple methods based on the existing `lidR` tools and it generally does not take more than 10 lines of code.

The following shows how to write your own functions `lasfilternoise` based on the available `lidR` tools. These example should not be considered as reference method for filtering the noise but as example to understand the logic behind the `lidR` design. We will denoise a given `las` file building different `lasfilternoise` functions like that:

```r
las = readLAS("file.las")
las = lasfilternoise(las, ...)
writeLAS(las, "denoised-file.las")
```
# Methods

## Basic denoise function

The most basic way to denoise your point-cloud is to remove points above a given threshold. While this method only allows to remove very big outliers it is also extremely simple. If your dataset is normalized, we can just use `lasfilter` to remove points above a threshold

```r
lasfilternoise = function(las, threshold)
{
  return(lasfilter(las, Z < threshold))
}
```

When your dataset is not normalized, and you do not want to normalize it for any good reason, one can take advantage of `lasunormalize`.

```r
lasfilternoise = function(las, threshold)
{
  lasnormalize(las, "delaunay")
  las2 = lasfilter(las, Z < threshold))
  lasunormalize(las2)
  lasunormalize(las) # remove side effect
  return(las2)
}
```

To understand the side effect see also [[las family]]

## Simple statistic outliers removal

A simple way to detect outliers is to measure the, let say, 95th percentile of height in different pixels (area based approach) and then in each pixel remove the points that belong above the 95th percentile plus, let say 20%. This can easily be built in `lidR` using `grid_metrics`, `lasclassify` and `lasfilter`. This should work either on normalized or raw point-clouds

```r
lasfilternoise = function(las, sensitivity, res)
{
  p95 = grid_metrics(las, quantile(Z, probs = 0.95), res)
  p95 = as.raster(p95)
  lasclassify(las, p95, "p95")
  las2 = lasfilter(las, Z < p95*sensitivity)
  las@data[, p95 := NULL] # remove side effect again
  return(las2)
}
```

Again the question relative to the side effect is a little bit technical and relative to memory optimization in `lidR`. If you are not comfortable with that you can read the `data.table` access by reference documentation and [[las family]]. If it is still unclear, just copy paste it or skip it in these specific cases.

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
   las@data[, Zdsm := NULL] # remove side effect

   return(las2)
}
```

While I cannot recommend these methods because they are not backup-ed by a peer-reviewed literature, they are simple and technically functional and can be seen has proof of concept.

# Apply over a `LAScatalog`

`lidR` has a function `catalog_apply` that allows to apply any function over an entire catalog. Here we will apply our custom `lasfilternoise` over a whole point cloud.

```r
lasfilternoise = function(las, sensitivity, res)
{
  p95 = grid_metrics(las, quantile(Z, probs = 0.95), res)
  p95 = as.raster(p95)
  lasclassify(las, p95, "p95")
  las2 = lasfilter(las, Z < p95*sensitivity)
  las@data[, p95 := NULL] # remove side effect again
  return(las2)
}

denoise = function(las)
{
  las = lasfilternoise(las, 1.2, 20)
  las = lasfilter(las, buffer == 0)
  
  # need to generate a filename because it is not automatically made
  # will make filename such as denoise_352344_5345987.las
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

As you can see the user can build its own simple functions and denoise the whole dataset. Obviously it is not as straightforward as a function `catalog_denoise(ctg)` and it is not the goal of `lidR` by the way. For EUR 2000-5000/year one can use `lasnoise` from LAStools that it is made for extremely efficient country wide data processing. For free you can develop your own ideas and apply them to test if they were good ideas :wink:. This last point is fundamental for the understanding of `lidR`. `lidR` is not an operational tools but a development tool and this idea does not apply only to the example of denoising which was only a pretext to write this page. This is the overall approach in `lidR` even if some ready-to-use production tools may sometime exist in `lidR`.
