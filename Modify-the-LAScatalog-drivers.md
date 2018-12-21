## Default: write in shapefiles

```r
library(lidR)

LASfile <- system.file("extdata", "MixedConifer.laz", package="lidR")
ctg <- catalog(LASfile)

opt_chunk_size(ctg) <- 80
opt_output_files(ctg) <- paste0(tempdir(), "/trees_{ID}")

ttops = tree_detection(ctg, lmf(3))
ttops
#> [1] "/tmp/RtmpzftOBx/trees_1.shp" "/tmp/RtmpzftOBx/trees_2.shp" 
#> [3] "/tmp/RtmpzftOBx/trees_3.shp" "/tmp/RtmpzftOBx/trees_4.shp"
```

## Write in geopackage files

```r
ctg@output_options$drivers$Spatial$extension <- ".gpkg"

ttops = tree_detection(ctg, lmf(3))
ttops
#> [1] "/tmp/RtmpzftOBx/trees_1.gpkg" "/tmp/RtmpzftOBx/trees_2.gpkg" 
#> [3] "/tmp/RtmpzftOBx/trees_3.gpkg" "/tmp/RtmpzftOBx/trees_4.gpkg"
```
## Write in a SQLite database

```r
library(RSQLite)

dbWrite_SpatialPointsDataFrame = function(x, path, name)
{
  x <- as.data.frame(x)
  con <- dbConnect(SQLite(), path)
  dbWriteTable(con, name, x, append = TRUE)
  dbDisconnect(con)
}

ctg@output_options$drivers$Spatial$write <- dbWrite_SpatialPointsDataFrame
ctg@output_options$drivers$Spatial$extension <- ".sqlite"
ctg@output_options$drivers$Spatial$object <- "x"
ctg@output_options$drivers$Spatial$path <- "path"
ctg@output_options$drivers$Spatial$param <- list(name = "trees")

opt_output_files(ctg) <- paste0(tempdir(), "/trees")

ttops = tree_detection(ctg, lmf(3))
ttops
#> [1] "/tmp/RtmpzftOBx/trees.sqlite" "/tmp/RtmpzftOBx/trees.sqlite" 
#> [3] "/tmp/RtmpzftOBx/trees.sqlite" "/tmp/RtmpzftOBx/trees.sqlite"

con <- dbConnect(SQLite(), ttops[1])
ttops <- dbReadTable(con, "trees")
```