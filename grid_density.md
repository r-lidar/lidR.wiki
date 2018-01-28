Map the pulse density

The function `grid_density` enable to map the pulse density. `grid_density` is a convenient shortcut for `grid_metrics(las, length(unique(pulseID)/(res^2)), res)`. In our example dataset we can observe that the pulse density is not homogeneous due to overlaps and aircraft pitch.

```r
lidar %>% grid_density %>% plot
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/pulse.png)