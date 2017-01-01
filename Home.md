![CRAN](https://img.shields.io/badge/CRAN-1.0.2-brightgreen.svg)  ![Github](https://img.shields.io/badge/Github-1.0.2-green.svg) ![Devel](https://img.shields.io/badge/devel-1.1.0.dev-yellowgreen.svg) ![licence](https://img.shields.io/badge/Licence-GPL--3-blue.svg)


## Changelog

### v1.1.0 (on github)

* New: `lastree()` for individual tree segmentation.
* New: `readLAS()` gains a parameter `filter` from `rlas (>= 1.1.0)`
* New: `roi_queries()` relies on `rlas (>= 1.1.0)` enabling to use streaming filters. This way it saves a lot of memory and it is much more faster.
* Change: `roi_queries()` lost the parameter `...` all the field are loaded by default.

###v1.0.1

* Changes: split the package in two parts. 'lidR' rely on 'rlas' to read binary files.

## How to quicky learn lidR

1. [LAS object structure](readLAS)
2. [plot a LAS object](lasplot)
3. [Filter a point cloud](lasfilter)
4. [Compute a set of metrics using an area based approach](grid_metrics)
5. [Classify and clip data from shapefiles](lasclassify)
6. [Manage a catalog of .las tiles](catalog)