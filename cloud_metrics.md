The function `cloud_metrics` works exactly like [[grid_metrics]] but it does not have neither `resolution` nor `start` parameters because it does not make cells. It only computes one or several metrics on a cloud of points based on the function given in the parameter. It is useful for computing metrics on a single plot inventory.

```r
metrics = cloud_metrics(lidar, myMetrics(Z, Intensity, ScanAngle))
```