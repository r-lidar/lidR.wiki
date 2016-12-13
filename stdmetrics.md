Standard metrics list

* `n`: number of points
* `area`: approximative actual area of a raster ![equation](http://www.sciweavers.org/tex2img.php?eq=%28X_%7Bmax%7D-X_%7Bmin%7D%29%5Ctimes%20%28Y_%7Bmax%7D-Y_%7Bmin%7D%29&bc=White&fc=Black&im=jpg&fs=10&ff=modern&edit=0)
* `angle`: average absolute scan angle
* `zmax`: maximum height
* `zmean`: mean height
* `zsd`: standard deviation of height distribution
* `zskew`: skewness of height distribution
* `zkurt`: kurtosis of height distribution
* `zentropy`: entropy of height distribution (see function entropy)
* `zqx`: x th percentile of height distribution
* `zpcumx`: cumulative percentage of return in the xth layer according to [Wood et al. 2008](http`://pubs.cif-ifc.org/doi/abs/10.5558/tfc84827-60) (see metrics named d1,d2, ...) 

![equation](http://www.sciweavers.org/tex2img.php?eq=d_n%20%3D%20%5Cint_0%5E%7Bn%20%5Cfrac%7Bz_%7Bmax%7D%7D%7B10%7D%7D%20f%28x%29dx&bc=White&fc=Black&im=jpg&fs=12&ff=modern&edit=0)

* `itot`: sum of intensities for each return
* `imax`: maximum intensity
* `imean`: mean intensity
* `isd`: standard deviation of intensity
* `iskew`: skewness of intensity distribution
* `ikurt`: kurtosis of intensity distribution
* `ipground`: percentage of intensity returned by points classified as "ground"
* `ipcumzqx`: percentage of intensity returned below the xth percentile of height

<img src="http://www.sciweavers.org/tex2img.php?eq=i_x%20%3D%20%5Cfrac%7B1%7D%7Bi_%7Btot%7D%7D%20%5Cint_0%5E%7Bx%7D%20i%28z%29dz&bc=White&fc=Black&im=jpg&fs=12&ff=modern&edit=0" align="center" border="0" alt="i_x = \frac{1}{i_{tot}} \int_0^{x} i(z)dz" width="135" height="40" />

* `ip1st`: percentage of intensity returned by 1st returns
* `ip2nd`: percentage of intensity returned by 2nd returns
* `ip3rd`: percentage of intensity returned by 3rd returns
* `ipxth`: percentage of intensity returned by xth returns
* `pxth`: percentage xth returns
* `pground`: percentage of returns classified as "ground"
* `ppulsexreturn`: percentage of pulse with x returns