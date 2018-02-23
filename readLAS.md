Read a `.las` or `.laz` file to build a `LAS` formal class.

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

To save memory only useful data are loaded. `readLAS` can take optional parameters `select` and `filter` that allow for selection of fields and point to be loaded. Removing useless data for your purposes saves memory.

```r
las = readLAS("file", select = "xyz")
las = readLAS("file", select = "xyzi", filter = "-keep_first")
las = readLAS("file", select = "* -i -u") #remove fields works since rlas (v1.1.10)
```

### header

A `LAS` object also contains a slot `@header` containing the header of the las file in a `LASheader` formal class. The `LASheader` contains two slots: `@PHB` contains the public header block and `@VLR` contains the variable length records. The list is labeled according to the las file format specification. See [public documentation of las file format](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) for more information about las headers.

```r
data   = las@data     # a data.table
header = las@header   # a formal class LASheader
phb    = header@PHB   # a list
vlr    = header@VLR   # a list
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

class        : LAS (LASF v1.2)
memory       : 4.4 Mb 
extent       : 684766.4 , 684993.3 , 5017773 , 5018007 (xmin, xmax, ymin, ymax)
area         : 53112.7 m² (convex hull)
points       : 81590 points,  56979 pulses
density      : 1.54 points/m²,  1.07 pulses/m²
field names  : X Y Z gpstime Intensity ReturnNumber NumberOfReturns Classification ScanAngle pulseID 
coord. ref.  : NA 

File signature:           LASF 
File source ID:           0 
Global encoding:          0 
Project ID - GUID:        0 
Version:                  1.2
System identifier:         
Generating software:      lidR R package 
File creation d/y:        54/2018
header size:              227 
Offset to point data:     227 
Num. var. length record:  0 
Point data format:        1 
Point data record length: 28 
Num. of point records:    81590 
Num. of points by return: 55756 21493 3999 342 0 
Scale factor X Y Z:       0.01 0.01 0.01 
Offset X Y Z:             0 0 0 
min X Y Z:                684766.4 5017773 0 
max X Y Z:                684993.3 5018007 29.97 
Variable length records:  void
```

- `area`: is computed with a convex hull. It is only an approximation if the shape of the data is not convex.
- `points` and `pulse density` are computed with the computed area. Therefore it suffers from the same approximation issue as `area`.

## WriteLAS

The function `writeLAS` enable to write las or laz file from `LAS` objects.
