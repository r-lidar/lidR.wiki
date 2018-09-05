> Document updated on April 12th and up-to-date with `lidR v1.5.0`

The `lasclip` family functions allows users to filter `LAS` objects and extract some spatial part of LiDAR data based on coordinates and shapes. `lasclip` functions are las filters (see [[las family]]).

## Clip a `LAS` object

The function `lasclip` is a generic function that accepts different objects, such as a `Polygon` or a `SpatialPolygonDataFrame`. In the first case a single `LAS` object is returned and in the second case a `list` of `LAS` objects is returned.

Some convenient versions of `lasclip` exist for simple shapes

```r 
lasclipCircle(las, xcenter, ycenter, radius)
lasclipRectangle(las, xleft, ybottom, xright, ytop)
lasclipPolygon(las, x, y)
```
    
The option parameter `inside` allows for retention of data inside or outside the shape.

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/clipCircle.png)

## Clip a `LAScatalog` object

The `lasclip` functions are compatible with `LAScatalog` (see [[catalog]]). Thus, the user can extract a region of interest from a catalog of many las/laz files. This feature partially overrides the use of the older [[catalog_queries]] functions. The argument `inside` is disabled in that case. This is to protect the user against loading dozens of gigabytes of data.

```r
ctg = catalog("path/to/folder")
las = lasclipCircle(ctg, xcenter, ycenter, radius)
```

The `select` and `filter` arguments are propagated to `readLAS` when used with a `LAScatalog`.

```r
las = lasclipCircle(ctg, xcenter, ycenter, radius, select = "xyz", filter = "-keep_first")
```

### Example: Simple extraction by polygon
This example show a situation where we would like to extract a point cloud from LAS to many smaller point clouds according to polygons in SHP file.

First we specify `LAScatalog`, output folder, import shapefiles and load names for output point clouds.

```r
LASfile = ‘path/to/lasfiles’
ctg = catalog(LASfile)
shapefile = rgdal::readOGR("path/to/shapefile") #this shapefile contain many polygons
filenames = shapefile@data[,1] #we load filenames that are present in dbf of shapefile
export_path = ‘path/to/exported/folder’
```
Then we clip LAS file according to polygons.
```r
for(polygon in shapefile@polygons) 
{
  name = paste(filenames[i], "las", sep=".") #produce filename with ‘.las’ extension
  polygon = polygon@Polygons[[1]] #get Polygon geometry
  lasclip(ctg,polygon,ofile=paste(export_path, name, sep="\\"))
}
```