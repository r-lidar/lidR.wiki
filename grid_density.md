> Document updated on June 10th 2018 and up-to-date with `lidR v1.5.0`

Map the point or pulse density

The function `grid_density` enables the user to map the point or pulse density. `grid_density` is actually a convenient shortcut for a user's code that could look like:

```r
las = readLAS("file.las")
laspulse(las)

density = function(pulses, area)
{
 pt = length(pulses)/area
 pu = length(unique(pulses))/area

 output = list(point_density = pt, pulse_density = pu)
 return(output)
}

d = grid_metrics(las, density(pulseID, 4*4), 4)
plot(d)
``` 

Actually the internals are a little more subtle but this is basically what `grid_density` is. In our example dataset we can observe that the pulse density is not homogeneous due to overlaps and aircraft pitch.

```r
plot(grid_density(las, 4))
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/pulse.png)