> Document updated on April 12th and up-to-date with `lidR v1.5.0`

The function `lasfilter` allows for filtering of the cloud of points based on a set of conditions. This function is inspired by `dplyr::filter` and works in the same way. In addition the header of the LAS object is recomputed to remain in accordance with the data and ensure to always return a valid `LAS` object. If you are interested by `lasfilter` you may also be interested by [[las family]] page.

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