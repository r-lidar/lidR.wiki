> Document updated on April 12th and up-to-date with `lidR v1.5.0`

The `lasclip` family functions enable the user to filter the `LAS` objects and extract some spatial part of LiDAR data based on coordinates and shapes. `lasclip` functions are las filters (see [[las family]]).

## Clip a `LAS` object

The function `lasclip` is a generic function that accept different objects such as a `Polygon` or a `SpatialPolygonDataFrame`. For the first one a single `LAS` object is returned and for the second one a `list` of `LAS` objects is returned.

Some convenient versions of `lasclip` exist for simple shapes

```r 
lasclipCircle(las, xcenter, ycenter, radius)
lasclipRectangle(las, xleft, ybottom, xright, ytop)
lasclipPolygon(las, x, y)
```
    
The option parameter `inside` allows for retention of data inside or outside the shape.

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/clipCircle.png)

## Clip a `LAScatalog` object

The `lasclip` functions are compatible with `LAScatalog` (see [[catalog]]). Thus, the user can extract a region of interest from a catalog of many las/laz files. This feature override a bit the use of the older [[catalog_queries]] functions. The argument `inside` is disabled in that case. This to protect the user against a bad usage that implies to load dozen of gigabytes of data.

```r
ctg = catalog("path/to/folder")
las = lasclipCircle(ctg, xcenter, ycenter, radius)
```

The `select` and `filter` arguments are propagated to `readLAS` when used with a `LAScatalog`.

```r
las = lasclipCircle(ctg, xcenter, ycenter, radius, select = "xyz", filter = "-keep_first")
```
