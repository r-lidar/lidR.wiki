`lasnormalize` substract a digital terrain model (DTM) to lidar data to normailze the data set. DTM can be read from external file such as GeoTiff or can be computed with the function [[grid_terrain]]. `lasnormalize` expect a RasterLaer object as DTM.

```r
dtm = grid_terrain(lidar, method = "kriging", k = 10L)
lnorm = lasnormalize(lidar, dtm)
```
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/lasnormalize.png)