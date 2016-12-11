`grid_terrain` enable to compute a digital terrain model (DTM). Three algorithms are available. The function rasterize the area with a given resolution. Then foreach pixel/raster it interpolates the ground elevation based on the points classified as "ground" according to LAS specifications (i.e. Classification = 2). The function does not classify the point. A function is available in the package [lidRextra](https://github.com/Jean-Romain/lidRExtra) for this job.

# knnidw

K-nearest neighbor (KNN) inverse distance weighning (IDW). For each raster the function looks for the k nearest ground points. The elevation is the inverse distance weighted mean elevation of these points. This is a fast and simple method but also a basic method.

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/knnidw.png)

```r
dtm = grid_terrain(lidar, res = 1, method = "knnidw", k = 6L)
```

# Akima

This method created by Hiroshi Akima is implemented in the package akima. It is a bivariate interpolation onto a grid for irregularly spaced input data. Bilinear or bicubic spline interpolation is applied to predict each pixel elevation. The method is fast and less basic.

```r
dtm = grid_terrain(lidar, res = 1, method = "akima", linear = F)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/dtm.jpg)

# Kriging

This method use universal kriging. This algorithm is complex and slow but provide the best terrain model if each parameters are properly chosen.

# Comparisons

```r
dtm1 = grid_terrain(lidar, method = "knnidw")
dtm2 = grid_terrain(lidar, method = "akima")
dtm3 = grid_terrain(lidar, method = "kriging")
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/dtmcompare.png)

# Ground point dominance

For each pixel in which contains ground actual points the value of the terrain elevation is the value of the lowest ground point. The ground points values overwrite the predicted values to ensure that ground points don't have negative values after normalization.
