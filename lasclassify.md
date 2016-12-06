The function `lasclassify` enable the classification of each point from geographic data contained in a shapefile or a raster file. So many applications can derive from this function. The following examples show how to remove lakes from the data using this tool and how to colorize the point cloud from RGB image.

## Use `lasclassify` with shapefiles to filter lakes

### Load the data and read a shapefile

```r
LASfile <- system.file("extdata", "Megaplot.laz", package="lidR")
shapefile_dir <- system.file("extdata", package = "lidR")
    
lidar = readLAS(LASfile)
lake  = rgdal::readOGR(shapefile_dir, "lake_polygons_UTM17")
```
    
### Classify the points

The function checks, for each polygon contained in the shapefile, if the points are in or out of the polygons. If a point is in a polygon the function attributes to this point the value of the shapefile's field passed in the parameter `field`. If the field does not exist it attributes a boolean value to the point. In the following example the field `lake` does not exist in the shapefile. The function creates a new field in the `lidar` object named `lake` with the binary information: `TRUE` (the point is in a lake), or `FALSE` (the point is not in a lake).

```r
lasclassify(lidar, lake, field="lake")
```
    
### Filter the lakes to retain only forest

```r
forest = lidar %>% lasfilter(lake == FALSE)

plot(lidar)
plot(forest)
```
    
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/plot-lake.jpg)

## Use `lasclassify` with rasters to colorize the point cloud

### Load the data and read a geoTIFF image

```r
lidar = readLAS(LASfile, XYZonly = T)
RGB   = raster::stack("<color.tif>") # create RasterStack object
```
### Classify the points

```r
# Get each channel in a RasterLayer
R = RGB@layers[[1]]
G = RGB@layers[[2]]
B = RGB@layers[[3]]

# Attribute the channels in fields R,G and B
lasclassify(lidar, R, "R")
lasclassify(lidar, G, "G")
lasclassify(lidar, B, "B")
```
### Compute the color and plot

```r
# Compute the color from each channel
lascolor(lidar, nbits = 8)

plot(lidar)
plot(lidar, color = "color")
```
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/colorize.png)

I used a google map screenshoot not accurately georeferenced to make this figure. Not the best at all. It's a proof of concept.
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/gmap.png)
