The `lasclip` family functions enable extraction of pieces of LiDAR data based on coordinates and shapes: 

    lasclipCircle(lidar, xcenter, ycenter, radius)
    lasclipRectangle(lidar, xleft, ybottom, xright, ytop)
    lasclipPolygon(lidar, x, y)
    
The option parameter `inside` allows for retention of data inside or outside the shape. The default behavior is `inside = TRUE`.

![](https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/clipCircle.png)
