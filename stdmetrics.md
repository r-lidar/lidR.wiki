`stdmetrics` and associated functions provide an easy way to compute several common metrics. This page provide a quick description of each predefined metric because their names associated with the documentation can be not enough explicit.

## Standard metrics list

* `n`: number of points
* `area`: approximative actual area of a raster (should be close to the square of the resolution but not on the edge)

![equation](http://mathurl.com/jxuy3yh.png)

* `angle`: average absolute scan angle
* `zmax`: maximum height
* `zmean`: mean height
* `zsd`: standard deviation of height distribution
* `zskew`: skewness of height distribution
* `zkurt`: kurtosis of height distribution
* `zentropy`: entropy of height distribution (see function entropy)
* `pzabovezmean`: percentage of returns above `zmean`
* `pzabovex`: percentage of returns above x.
* `zqx`: x<sup>th</sup> percentile (quantile) of height distribution
* `zpcumx`: cumulative percentage of return in the x<sup>th</sup> layer according to [Wood et al. 2008](http://pubs.cif-ifc.org/doi/abs/10.5558/tfc84827-60) (see metrics named d<sub>1</sub>, d<sub>2</sub>, ...) 

![equation](http://mathurl.com/h2dq7jj.png) 

with ![equation](http://mathurl.com/4dnm2yr.png) the probability distribution of elevations

* `itot`: sum of intensities for each return
* `imax`: maximum intensity
* `imean`: mean intensity
* `isd`: standard deviation of intensity
* `iskew`: skewness of intensity distribution
* `ikurt`: kurtosis of intensity distribution
* `ipground`: percentage of intensity returned by points classified as "ground"
* `ipcumzqx`: percentage of intensity returned below the x<sup>th</sup> percentile of height

![equation](http://mathurl.com/j2ypkw4.png)

* `ip1st`: percentage of intensity returned by 1<sup>st</sup> returns
* `ip2nd`: percentage of intensity returned by 2<sup>nd</sup> returns
* `ip3rd`: percentage of intensity returned by 3<sup>rd</sup> returns
* `ipxth`: percentage of intensity returned by x<sup>th</sup> returns
* `pxth`: percentage x<sup>th</sup> returns
* `pground`: percentage of returns classified as "ground"