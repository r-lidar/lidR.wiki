> Document updated on June 10th 2018 and up-to-date with `lidR v1.5.0`

The same as [[grid_metrics]] but with hexagonal cells.

```r
pix = grid_metrics(lidar, max(Z), 2)
hex = grid_hexametrics(lidar, max(Z), 2)

plot(hex)
plot(pix)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/hexbinmetrics.png)