> Document updated on April 12th and up-to-date with `lidR v1.5.0`

Retrieve each individual flightline by attributing a number to each point. The function depends on the GPS time to retrieve each individual flightline. In a continuous dataset, once points are ordered by GPS time, the time between two consecutive points does not exceed a few milliseconds. If the time between two consecutive points is too long it means that the second point is from a different flightline. The default threshold is 30 seconds. A column `flightlineID` is added in the original object. Indeed `lasflightline` is a las updater function. See [[las family]].

```r
las = readLAS("<file.las>")
plot(las)

lasflightline(lidar)

plot(lidar, color = "flightlineID")
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/flightlines.png)




