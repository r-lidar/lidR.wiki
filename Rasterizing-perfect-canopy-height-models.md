The following page shows how to compute a canopy height model in the R environment using the `lidR` package. The file used in this work can be downloaded [here](http://lastools.org/download/drawno.laz). This work is the "lidR version" of the blog article published on [rapidlasso.com](https://rapidlasso.com/2014/11/04/rasterizing-perfect-canopy-height-models-from-lidar/) by Martin Isenburg and is therefore deeply inspired from it. We will use the same file to do (almost) the same things.

As Martin said in his article, in the literature, authors often compute canopy height model (CHM) without describing the process that was used to create the CHM. There are many ways of achieve such task and we will discribe here what `lidR` propose.

## Open the file

```r
library(lidR)
las = readLAS("drawno.laz")
plot(las)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/drawno.png)

## Normalization

First we height-normalize the LiDAR using [[lasnormalize]]. Points were already classified as ground/vegetation.

```r
las = lasnormalize(las, method = "kriging")
```

## Griding the highest points

The first method and the simplest one consists in returning the highest z coordinates among all LiDAR returns falling into the corresponding n by n meter area (e.g. 0.5 by 0.5 meter).

```r
chm1 = grid_canopy(las, 0.5)
plot(chm1)
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/drawno-chm-localmax0.5.png)

At this resolution, the resulting CHM is full of empty pixels and so called "pits". Theses empty pixels and pits are harmful for subsequent analysis consistency. A simple improvement proposed in by Martin Isenburg in lastools can be obtained by replacing each LiDAR return with a small disk. `lidR` package enable for such feature too.

```r
chm2 = grid_canopy(las, 0.5, subcircle = 0.2)
plot(chm2)
``` 

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/drawno-chm-localmax-subcirc0.2.png)

The resulting CHM does not contains empty pixels anymore. However the resolution is still rough. Lets try with a higher resolution (e.g. 0.25 by 0.25)

```r
chm3 = grid_canopy(las, 0.25, subcircle = 0.2)
plot(chm3)
``` 

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/drawno-chm-localmax0.25-subcirc0.2.png)

Here a trade-off between the subcircle parameter and the resolution can be found to avoid the few occurring empty pixels. An interpolation of empty pixel can also be done too (look at parameter `na.fill`). However, griding the highest returns will often leave empty pixels in the CHM at high resolution even by "subcircling" the points. Moreover the CHM still have pits.

## Triangular irregular network

Another popular approach to avoid the empty pixel problem consists in the interpolation of first returns with a triangulated irregular network (TIN) and then rasterizing it onto a grid to create the CHM. This can be implemented in `lidR` with `grid_tincanopy`. Here the algorithm used the highest returns per grid cell and create a TIN over these returns. Then a linear interpolation is done within each triangle.

```r
chm4 = grid_tincanopy(las, 0.25, 0)
plot(chm4)
``` 

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/drawno-chm-tin0.25.png)

As explain by Martin Isenburg the result has no more empty pixels but is full of pits because *many laser pulses manage to deeply penetrate the canopy before producing the first return*. In this context Khosravipour et al. developed a "pit-free" algorithm for lastools. This algorithm is implemented in `lidR` too. It consist basically in several layers of triangulation at different elevations. In the following example at z = 0 (classical triangulation, this is why there was a 0 in previous example) and at 2, 5, 10 and 15 meters.

```r
chm5 = grid_tincanopy(las, thresholds = c(0,2,5,10,15), max_edge = 1)
plot(chm5)
``` 

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/drawno-chm-pitfree0.25.png)

This CHM look nice. No empty pixels and all the pits are gone. However it is still not perfect. Some shallow pits still remain. This can maybe be solve by playing with the `max_edge` parameter but let try another thing.

## The last but not the least

In his article Martin Isenburg ended his demonstration with the pitfree algorithm combined with the subcircling tweak. Let do the same with `lidR` and we get a really nice CHM without empty pixels or pits!

```r
chm6 = grid_tincanopy(las, c(0,2,5,10,15), 1, subcircle = 0.2)
plot(chm6)
```

![](https://github.com/Jean-Romain/lidR/blob/gh-pages/images/drawno-chm-pitfree0.25-subcirc0.2.png?raw=true)

## Warning

`lidR` **is not** lastools. It is not as powerful, fast and efficient as lastools. I implemented some algorithms according to the publications found and some key pieces of code are written in C++ to ensure the package to be efficient but `lidR` remains relatively slow and use a lot of memory (RAM). 

Indeed the ability to manipulate LiDAR data with ease into R has a cost. This cost is computation times and RAM memory usage because of R itself. Solving this problem at the C++ level is not so hard but doing so, we would loose all the interest of working within R. 

Therefore if you plan to triangulate first returns + subcircled them (8 times more points) on large area with a hight point density your are likely to kill your computer! `lidR` is designed for research purposes mainly. Try, explore, create this is how this package is designed!
