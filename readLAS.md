> Document updated on April 12th 2018 and up-to-date with `lidR v1.5.0`

This function reads one or several `.las` or `.laz` file(s) to build a `LAS` formal class.

```r
library(lidR)
las = readLAS("myfile.las")
```

##  Basic structure of a `LAS` formal class

A `LAS` formal class is composed of three slots: `@data`, `@header` and `@crs`

### data

A `LAS` object contains a `data.table` in the slot `@data` with the data read from `.las` or `.laz` file(s). The columns of the table are named after the [LAS specification](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) version 1.4. The existing names are as follows:

- `X` `Y` `Z` 
- `Intensity`
- `gpstime`
- `ReturnNumber`
- `NumberOfReturns`
- `ScanDirectionFlag`
- `EdgeOfFlightline`
- `Classification`
- `Synthetic_flag` (requiers `rlas >= 1.2.2`)
- `Withheld_flag` (requiers `rlas >= 1.2.2`)
- `Keypoint_flag` (requiers `rlas >= 1.2.2`)
- `ScanAngle`
- `UserData`
- `PointSourceID`
- `R` `G` and `B`
- `NIR`

### header

A `LAS` object also contains a slot `@header` that contains the header of the las file in a `LASheader` formal class. A `LASheader` class contains two slots: `@PHB` contains the public header block and `@VLR` contains the variable length records. The list is labeled according to the las file format specification. See [public documentation of las file format](http://www.asprs.org/wp-content/uploads/2010/12/LAS_1_4_r13.pdf) for more information about las headers.

```r
data   = las@data     # a data.table
header = las@header   # a formal class LASheader
phb    = header@PHB   # a list
vlr    = header@VLR   # a list
```

## crs

This slot stores the coordinate reference system if properly read in the file. This slot is a `CRS` formal class from the `sp` package.

# Memory considerations

This section is of **major importance**. R is weak at memory management. One important point is that it enables manipulation of only 32-bit integers and 64 bit-decimal numbers. But the las specification states, for example, that the intensity is stored on 16 bits. When read in R it must be converted to 32 bits and therefore uses twice as much memory than is actually required. Worse, the return numbers are stored on 3 bits in las files and 32 bits in R. We thus use 11 times more memory than is actually required. Last but not least, flags are stored on 1 bit, we use 32. 32 times more memory than is needed.

Because of the way R is designed, las data uses a large amount of memory when loaded into R. There are many other thing to say about R memory management. [[las family]] addresses another facet of the problem. To deal with this limitation `readLAS` has two optimizations:

## Parameter `select`

To save memory only useful data can be loaded. `readLAS` can take an optional parameter `select` which enables the user to selectively load the data of interest (DOI). For example one can load only the `X Y Z` fields. This selection is done at the C++ level while reading and is memory-optimized.

```r
las = readLAS("file", select = "xyz")
las = readLAS("file", select = "xyzi")
las = readLAS("file", select = "* -i -u") # Negation works too
```

## Parameter `filter`

If `select` enables the user to select "columns" while reading, `filter` enables selection of rows while reading. Again the selection is done at the C++ level while reading and is memory-optimized. Not a single bit is lost at the R level. Removing useless data for your purposes at reading time saves memory and increases computation time.

```r
las = readLAS("file", filter = "-keep_first")
las = readLAS("file", select = "xyzi", filter = "-keep_first -drop_z_below 5")
```

## Conclusion

If you know in advance that you don't want to use the returns below 5 meters and you don't want to use the flags and the intensities just don't read them! But don't drive yourself crazy over memory. It matters if you load large amounts of data on a regular laptop. If you are working with 400 m² plots it does not really matter.