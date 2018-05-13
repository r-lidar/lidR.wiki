This function reads one or several `.las` or `.laz` file(s) to build a `LAS` formal class.

```r
library(lidR)
las = readLAS("myfile.las")
```

##  Basic structure of a `LAS` formal class

A `LAS` formal class is composed of three slots: `@data`, `@header` and `@crs`

### data

A `LAS` object contains a `data.table` in the slot `@data` with the data read from the `.las` or `.laz` file(s). The following fixed names enable access to the data and correspond to the [LAS specification](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) version 1.4.

- `X` `Y` `Z` 
- `Intensity`
- `gpstime`
- `ReturnNumber`
- `NumberOfReturns`
- `ScanDirectionFlag`
- `EdgeOfFlightline`
- `Classification`
- `Synthetic_flag`
- `Withheld_flag`
- `Keypoint_flag`
- `ScanAngle`
- `UserData`
- `PointSourceID`
- `R` `G` and `B`
- `NIR`
### header

A `LAS` object also contains a slot `@header` containing the header of the las file in a `LASheader` formal class. The `LASheader` contains two slots: `@PHB` contains the public header block and `@VLR` contains the variable length records. The list is labeled according to the las file format specification. See [public documentation of las file format](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) for more information about las headers.

```r
data   = las@data     # a data.table
header = las@header   # a formal class LASheader
phb    = header@PHB   # a list
vlr    = header@VLR   # a list
```

## crs

This slot stores the coordinate reference system if properly read in the file. This slot is a `CRS` formal class from the `sp` package.

# Memory considerations

This section is of **major importance**. R is weak at memory management. One important point is that it enables to manipulated only 32 bits integers and 64 bits decimal numbers. But the las specification states, for example, that the intensity is stored on 16 bits. When read in R it must be converted to 32 bits and uses therefore twice more memory than actually required. Worst the return numbers are stored on 3 bits in a last files and 32 bits in R. We use 11 times more memory than actually required. The last but not the least, flags are store on 1 bits, we use 32, 32 times more memory than required.

Because of the R design, the las data use a large amount of memory when loaded into R. There are many other thing to say about R memory management. [[las family]] address another face of the problem. To deal with this limitation `readLAS` propose two optimizations:

## Parameter `select`

To save memory only useful data can be loaded. `readLAS` can take an optional parameter `select` which enable the user to selectively load only the data of interest (DOI). For example one can load only the `X Y Z` fields. This selection is done at the C++ while reading and is memory optimized.

```r
las = readLAS("file", select = "xyz")
las = readLAS("file", select = "xyzi")
las = readLAS("file", select = "* -i -u") # Negation works since rlas (v1.1.10)
```

## Parameter `filter`

If `select` enables the user to select "columns" while reading, `filter` enables the user to filter rows while reading. Again the selection is done at the C++ level while reading and is memory optimized. Not a single bit is lost at the R level. Removing useless data for your purposes saves memory.


```r
las = readLAS("file", filter = "-keep_first")
las = readLAS("file", select = "xyzi", filter = "-drop_z_below 5")
```

## summary function

```r
las = readLAS("file.las")
summary(las)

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
