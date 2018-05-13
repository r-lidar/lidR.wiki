> Document updated on April 12th and up-to-date with `lidR v1.5.0`

The function `lasfilter` enables users to filter point clouds based on a set of conditions. This function is inspired by `dplyr::filter` and works in the same way. In addition, the header of the LAS object is recomputed to remain in accordance with the data and to ensure it always returns a valid `LAS` object. If you are interested in `lasfilter` you may also be interested in the [[las family]] page.

```r
las = readLAS(...)

firstReturns = lasfilter(las, ReturnNumber == 1)
vegetation = lasfilter(las, Classification != 2)
first0 = lasfilter(las, ReturnNumber == 1, ScanAngle == 0)
```

Some `lasfilter` functions are already defined in the package with aliased names.

```r
lasfilterfirst(las)
lasfilterlast(las)
lasfilterfirstlast(las)
lasfilterfirstofmany(las)
lasfiltersingle(las)
lasfilterground(las)
```