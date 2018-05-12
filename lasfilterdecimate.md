> Document updated on April 12th and up-to-date with `lidR v1.5.0`

`lasfilterdecimate` is designed to reduce the density of a dataset. It can produce output datasets that have uniform densities throughout the coverage area. It can also reduce density to reach a given pulse density for the whole dataset area without homogenization.

## Pulse density map

The function [[grid_density]] enables the user to map the density. In the example dataset we can observe that the pulse density is not homogeneous due to overlaps and aircraft pitch.

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/pulse.png)

## Thin homogeneously

The `lasfilterdecimate` function by default will rasterize the space. For each cell, the proportion of pulses that will be retained is computed from the actual density and the desired density. Then, points are randomly removed in each cell. The input cell size must be large enough to compute a coherent local density but small enough to achieve something homogeneous. 

```r
thinned = lasfilterdecimate(las, density = 1, res = 5)
plot(grid_density(thinned))
```
    
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/pulse-homogeise-true.png)

In this figure we can observe that the new thinned lidar dataset now has an homogeneous density. In areas where the expected density is greater than the actual density it returns an unchanged set of points (it cannot increase the density).

## Thin non-homogeneously

If the optional parameter `homogenize` is set to `FALSE`, the algorithm used to thin the data will randomly remove points to reach a given density on the whole dataset. In this case the pattern of density variations is conserved.

```r
thinned = lasfilterdecimate(las, 1, homogenize = FALSE)
plot(grid_density(thinned))
```
    
![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/pulse-homogeneise-false.png)

`lasfilterdecimate` is a las filter function. See [[las family]].