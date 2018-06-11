> Document updated on June 10th and up-to-date with `lidR v1.5.0`

`grid_terrain` enables the user to compute a digital terrain model (DTM). Three algorithms are available. The function rasterizes the area with a given resolution: for each pixel/cell location it interpolates the ground elevation based on the points classified as "ground" according to LAS specifications (i.e. Classification = 2). The function does not classify the points; the function [[lasground]] is dedicated to this task.

# knnidw

K-nearest neighbor (KNN) inverse-distance weighting (IDW). For the center of each cell the function looks for the k-nearest ground points. The elevation is the inverse-distance weighted mean elevation of these points. This is a fast and simple method, but also a basic method.

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/knnidw.png)

```r
dtm = grid_terrain(lidar, res = 1, method = "knnidw", k = 6L, p = 1)
```

# Delaunay

This method is a Delaunay triangulation of the ground points with a linear interpolation within each facet. The method is fast, efficient and parameter free.

```r
dtm = grid_terrain(lidar, res = 1, method = "delaunay")
```

# Kriging

This method uses universal kriging. This algorithm is complex and slow but provides the best terrain model if each parameter is properly chosen.

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/dtm.jpg)

# Comparisons

```r
dtm1 = grid_terrain(lidar, method = "knnidw")
dtm2 = grid_terrain(lidar, method = "delaunay")
dtm3 = grid_terrain(lidar, method = "kriging")
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/dtmcompare.png)
