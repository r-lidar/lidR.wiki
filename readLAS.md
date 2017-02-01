Read a `.las` or `.laz` file to build a `LAS` object.

```r
library(lidR)
las = readLAS("myfile.las")
```

##  Basic structure

### data

A `LAS` object contains a `data.table` in the slot `@data` with the data read from the `.las` or `.laz` file. The following names enable access to the data and correspond to the [LAS specification](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) version 1.4.

- `X` `Y` `Z` `Intensity` and `gpstime`
- `ReturnNumber`
- `NumberOfReturns`
- `ScanDirectionFlag`
- `EdgeOfFlightline`
- `Classification`
- `ScanAngle`
- `UserData`
- `PointSourceID`
- `R` `G` and `B`

To save memory only useful data are loaded. `readLAS` can take optional parameters which allows selection of fields to be loaded. Removing useless fields for your purposes saves memory.  Default loads all the fields minus `UserData`, `EdgeOfFlighline` and `PointSourceID`.

### header

A `LAS` object also contains a slot `@header` containing a the header of the las file in a `LASheader` object. The `LASheader` contains a`list` in the slot `@data`. The list is labeled according to the las file format specification. See [public documentation of las file format](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) for more information.

```r
data   = las@data            # a data.table
header = las@LASheader@data  # a list
```

## Dynamically computed fields

When a `LAS`  object is built, other information can be computed:

If the file contains a field `gpstime`

- `pulseID`: a number which identifies each pulse allowing the source beam for each point to be known (see [[laspulse]])
- `flightlineID`: a number which identifies the flightline allowing the flightline for each point to be known (see [[lasflightline]])

If the file contains the fields `R` `G` and `B`

- `color`:  a string containing the hexadecimal names of the RGB colors of each point. Useful to plot a point cloud containing RGB data. (see [[lascolor]])


## summary function

```r
summary(lidar)

class        : LAS
memory       : 4.4 Mb 
extent       : 684766.4 , 684993.3 , 5017773 , 5018007 (xmin, xmax, ymin, ymax)
area         : 53112.7 m^2
points       : 81590 points
pulses       : 56979 pulses
point density: 1.54 points/m^2
pulse density: 1.07 pulses/m^2
fields       : 10 
field names  : X Y Z gpstime Intensity ReturnNumber NumberOfReturns Classification ScanAngle pulseID
```

- `area`: is computed with a convex hull. It is only an approximation if the shape of the data is not convex.
- `points` and `pulse density` are computed with the computed area. Therefore it suffers from the same approximation issue as `area`.

## WriteLAS

The function `writeLAS` enable to write las or laz file from `LAS` objects.
