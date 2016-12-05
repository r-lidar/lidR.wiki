Retrieve each individual pulse by attributing a number to each point. The function depends on the GPS time to retrieve each individual beam. A column pulseID is added in the slot @data

```r
lidar = readLAS("<file.las>", pulseID = FALSE) # Do not compute the pulseID during the loading
plot(lidar)
plot(lidar, color = "pulseID") # Error

laspulse(lidar)

plot(lidar, color = "pulseID")
```