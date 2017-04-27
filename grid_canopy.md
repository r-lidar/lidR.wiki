`grid_canopy` creates a canopy surface model (CSM) using a LiDAR cloud of points. (see also [[grid_tincanopy]] and [[Rasterizing perfect canopy height models]])

# Default usage

Using the local maximum algorithm, it assigns the elevation of the highest return within each grid cell to the grid cell center. It returns an object of class `grid_metrics`. A `grid_metrics` object is a `data.table` and therefore a `data.frame`, but because it is also a `grid_metrics` object you can plot it easily or you can  cast it into a `RasterLayer`

```r
canopy = grid_canopy(lidar)
plot(canopy)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/gridMetrics-canopy.jpg)

`grid_canopy` has an optional parameter `res`. The cell size is the square of the resolution. Default is 2.

```r
canopy = grid_canopy(lidar, res = 2)
```

# Subcircle

Asking for a high resolution CSM using the local maximum algorithm with and a low pulse density cannot work. The resulting CSM is full of empty pixels and so called "pits". A simple improvement proposed by [Martin Isenburg](https://rapidlasso.com/2014/11/04/rasterizing-perfect-canopy-height-models-from-lidar/) can be obtained by replacing each LiDAR return with a small disk. It make sense because the laser beam has a diameter. `grid_canopy` implement Martin Isenburg' algorithm. The option `subcircle = 0.1` replaces each return by a 8 points around the initial one with a radius of 10 centimeter.

```r
lidar %>% grid_canopy(res = 1) %>% plot
lidar %>% grid_canopy(res = 1, subcircle = 0.2) %>% plot
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/canopy-pit.png)

# Interpolation

Another way to fill "pits" is to interpolate empty pixels. Such task can be achieved with the `na.fill` parameter. The available interpolation methods are the same than in [[grid_terrain]] because it relies internally on the same code.
