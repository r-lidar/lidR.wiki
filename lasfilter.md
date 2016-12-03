The function `lasfilter` allows for filtering of the cloud of points based on a set of conditions. This function is inspired by `dplyr::filter` and works in the same way. In addition the header of the LAS object is recomputed to remain in accordance with the data.

## Get only the first returns

```r
firstReturns = lidar %>% lasfilter(ReturnNumber == 1)
```
    
## Get only non-ground returns

```r
vegetation = lidar %>% lasfilter(Classification != 2)
```
    
## Get only first returns with a scan angle of 0 degrees

```r
first0 = lidar %>% lasfilter(ReturnNumber == 1, ScanAngle == 0)
```
    
# Alias

Some lasfilter functions are already defined in the package with aliased names.

```r
lidar %>% lasfilterfirst
lidar %>% lasfilterlast
lidar %>% lasfilterfirstlast
lidar %>% lasfilterfirstofmany
lidar %>% lasfiltersingle
lidar %>% lasfilterground
```