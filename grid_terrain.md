`grid_terrain` enable to compute a digital terrain model (DTM). Two algorithms are avaible. The function rasterize the area with a given resolution. Then foreach pixel/raster it interpols the ground elevation based on the points classify as "ground" according to LAS specifications (i.e. Classification = 2). The function does not classify the point. A function is avaible in the package [lidRextra](https://github.com/Jean-Romain/lidRExtra) for this job.

# knn_idw

K-nearest neighborgh (KNN) inverse distance weighning (IDW). For each raster the function looks for the k nearest ground points. The elevation is the inverse distance weighted mean elevation of these points. This method is implemented in package kknn.

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/knnidw.png)

```r
dtm = grid_terrain(lidar, res = 1, method = "knn_idw", k = 3)
```

# Akima

This method created by Hiroshi Akima is implemented in the package akima. It is a bivariate interpolation onto a grid for irregularly spaced input data. LBilinear or bicubic spline interpolation is applied to predict each pixel elevation.

```r
dtm = grid_terrain(lidar, res = 1, method = "akima", linear = F)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/dtm.jpg)

# Ground point dominance

For each pixel in which contains ground actual points the value of the terrain elevation is the value of the lowest ground point. The ground points values overwrite the predicted values to ensure that ground points don't have negative values after normalisation.
