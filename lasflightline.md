Retrieve each individual flightline by attributing a number to each point. The function depends on the GPS time to retrieve each individual flightline. In a continuous dataset, once points are ordered by GPS time, the time between two consecutive points does not exceed a few milliseconds. If the time between two consecutive points is too long it means that the second point is from a different flightline. The default threshold is 30 seconds. A column `flightlineID` is added in the slot @data

```r
# Do not compute the flightlineID during the loading
lidar = readLAS("<file.las>", flightlineID = FALSE)
plot(lidar)
plot(lidar, color = "flightlineID") # Error

lasflightline(lidar)

plot(lidar, color = "flightlineID")
```

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/flightlines.png)




