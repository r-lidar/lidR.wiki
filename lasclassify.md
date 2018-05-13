> Document updated on April 12th and up-to-date with `lidR v1.5.0`

The function `lasclassify` enables the user to add an extra attribute to each point from geographic data contained in a shapefile (`SpatialPolygonsDataFrame`) or a raster file (`RasterLayer`). Many applications utilize this function. The following examples show how to remove lakes from the data using this tool and how to colorize the point cloud from an RGB image.

## Use `lasclassify` with shapefiles to filter lakes

### Load the data and read a shapefile

```r
LASfile <- system.file("extdata", "Megaplot.laz", package="lidR")
shapefile_dir <- system.file("extdata", package = "lidR")
    
las = readLAS(LASfile)
lake  = rgdal::readOGR(shapefile_dir, "lake_polygons_UTM17")
```
    
### Classify the points

The function checks, for each polygon contained in the shapefile, whether the points are in or out of the polygons. If a point is in a polygon the function attributes to this point a value from the table of attributes in the shapefile. The name of the data used is passed to the parameter `field`. If the field does not exist it attributes a Boolean value to the point. In the following example the field `lake` does not exist in the shapefile. The function creates a new field in the `LAS` object named `lake` with the binary information: `TRUE` (the point is in a lake), or `FALSE` (the point is not in a lake).

```r
lasclassify(las, lake, field="lake")
```
    
### Filter the lakes to retain only forest

The `las` variable has a new column named `lake`. We can used it to filter the point cloud with `lasfilter`.

```r
forest = lasfilter(las, lake == FALSE)

plot(las)
plot(forest)
```
    
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/plot-lake.jpg)

## Use `lasclassify` with rasters to colorize the point cloud

### Load the data and read a geoTIFF image

If you have a geo-referenced RGB image you can used it with `lasclassify` to merge the color with an uncolorized point cloud.

```r
lidar = readLAS(LASfile, XYZonly = T)
RGB   = raster::stack("<color.tif>") # create RasterStack object
```
### Classify the points

```r
# Get each channel in a `RasterLayer`
R = RGB@layers[[1]]
G = RGB@layers[[2]]
B = RGB@layers[[3]]

# Attribute the channels in fields R, G and B
lasclassify(las, R, "R")
lasclassify(las, G, "G")
lasclassify(las, B, "B")
```
### Compute the color and plot

```r
# Compute the color from each channel
lascolor(las, nbits = 8)

plot(las)
plot(las, color = "color")
```
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/colorize.png)

## Other applications

This is a generic tool and its possible applications are not limited. For example, this function internally drives the function [[lasclip]] when used with a `SpatialPolygonsDataFrame`.