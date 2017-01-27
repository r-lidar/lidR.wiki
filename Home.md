![CRAN](https://img.shields.io/badge/CRAN-1.0.2-brightgreen.svg)  ![Github](https://img.shields.io/badge/Github-1.0.2-green.svg) ![Devel](https://img.shields.io/badge/devel-1.1.0.dev-yellowgreen.svg) ![licence](https://img.shields.io/badge/Licence-GPL--3-blue.svg)

## Changelog

### v1.1.0 (on github)

#### News
* New: `lastree()` for individual tree segmentation (work in progress)
* New: `readLAS()` gains a parameter `filter` from `rlas (>= 1.1.0)`
* New: `catalog_queries()` relies on `rlas (>= 1.1.0)` enabling to use streaming filters. This way it saves a lot of memory and it is twice faster.

#### Changes
* Change: `colorPalette` parameter in `plot.LAS()` expect now a list of colors instead of a function. Use `height.colors(50)` instead of `height.colors`
* Change: the header of a LAS object is now an S4 class called `LASheader`
* Change: the spatial interpolation method called `akima` is now called `delaunay` because it corresponds to what is actually computed. Function loosed its parameter `linear`.
* Change: the spatial interpolation method called `kriging` perform now a KNN kriging.
* Change: `catalog_queries()` lost the parameter `...` all the fields are loaded by default.
* Change: removed `lasterrain()` which was not consistent with other functions and not useful

#### Fixes
* Fix: the header of LAS objects automatically updates `Number of point records` and `Number of nth return`.
* Fix: `lasnormalize()` updates the header and return warnings for some behaviors
* Fix: [#39](https://github.com/Jean-Romain/lidR/issues/39) - interpolation with duplicated ground points

## How to quickly learn lidR

1. [LAS object structure](readLAS)
2. [plot a LAS object](lasplot)
3. [Filter a point cloud](lasfilter)
4. [Compute a set of metrics using an area based approach](grid_metrics)
5. [Classify and clip data from shapefiles](lasclassify)
6. [Manage a catalog of .las tiles](catalog)
7. [Tree segmentation from A to Z](https://github.com/Jean-Romain/lidR/wiki/Tree-segmentation-from-A-to-Z)