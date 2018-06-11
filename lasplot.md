> Document updated on June 10th 2018 and up-to-date with `lidR v1.5.0`

`lidR` provides a simple `plot` function to plot a 3D a LAS object. It is based on the `rgl` package. The `rgl` package is amazing but has some difficulties holding large point clouds. We are also developing [our own viewer](https://github.com/Jean-Romain/PointCloudViewer) to overcome this issue. This viewer is fully compatible with `lidR` but still in heavy development.

## Default plotting

Without parameters it plots `X`,`Y`,`Z` in 3D with a classic color palette.

```r
plot(las)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/plot3d_1.jpg)

## Change the color palette

```r
plot(las, colorPalette = terrain.colors(50))
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/plot3d_2.jpg)

## Choose the field used to colorize

The parameter `color` expects the name of the field you want to use to colorize the points. Default is `Z`

```r
plot(las, color = "Intensity", colorPalette = heat.colors(50))
```

If your file contains RGB data, a field `color` can be automatically added with [[lascolor]].

```r
lascolor(las)
plot(las, color ="color" )
```

## Outliers

The `trim` parameter enables trimming of values when outliers break the color palette range. For example, `Intensity` often contains large outliers. The palette range would be too large and most of the values will be considered as "very low", so everything will appear in the same color. The parameter `trim` enables a given percentage of highest values to be ignored. In the following example the intensity values greater than the 99th percentile are all the same color.

```r
plot(lidar, color="Intensity", colorPalette = heat.colors(50), trim=0.99)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/plot3d_3.jpg)