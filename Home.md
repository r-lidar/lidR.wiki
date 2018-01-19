![CRAN](https://img.shields.io/badge/CRAN-1.3.0-brightgreen.svg)  ![Github](https://img.shields.io/badge/Github-1.4.0-green.svg) ![licence](https://img.shields.io/badge/Licence-GPL--3-blue.svg) [![NEWS](https://img.shields.io/badge/NEWS-click_here-red.svg)](https://github.com/Jean-Romain/lidR/blob/master/NEWS.md) ![build](https://travis-ci.org/Jean-Romain/lidR.svg?branch=master) [![coverage](http://codecov.io/github/Jean-Romain/lidR/coverage.svg?branch=devel)](https://codecov.io/gh/Jean-Romain/lidR/branch/devel)

Wiki pages are not always up-to-date. The official documentation is the unique up-to-date document. Wiki pages provide some useful information and I try to keep everything up-to-date but if something does not work it is maybe because you are reading an outdated page. Feel free to modify, correct, add or update the content :wink: 

## How to quickly learn lidR

1. [LAS object structure](readLAS)
2. [plot a LAS object](lasplot)
3. [Filter a point cloud](lasfilter)
4. [Compute a set of metrics using an area based approach](grid_metrics)
5. [Classify and clip data from shapefiles](lasclassify)
6. [Rasterizing perfect canopy height models](https://github.com/Jean-Romain/lidR/wiki/Rasterizing-perfect-canopy-height-models)
7. [Tree segmentation from A to Z](https://github.com/Jean-Romain/lidR/wiki/Tree-segmentation-from-A-to-Z)
8. [Manage a catalog of .las tiles](catalog)

## Advanced usages

1. Process an entire catalog using built in functions (soon)
2. Process a big file using few memory using a single file catalog (soon)
3. Be clever, save memory and computation time (soon)

## Frequently asked questions

#### Can I use lidR with a point cloud sampled from another source than ALS?

As long as you can provide a table with, at least, three columns called `X`, `Y`, `Z`, you can convert it in `LAS` object with the function `LAS()`. However some algorithm may be unsuitable for your dataset. An obvious example is the tree segmentation: the algorithms are designed for ALS and they don't make sense on TLS data for example.

#### Does lidR use lastools under the hood?

No. `lastools` is a mainly closed-source and licensed software suite. If so, it might violate `lastools` copyright and might be illegal. The CRAN would not accept a package making external call to close-source binaries and even if it were the case, main `lastools` binaries are provided for MS Windows only. So the package would not be workable on Mac OS or GNU/Linux. You may be confused because the functions naming sometime overlap with `lastools`'s executables or because `lidR` relies on the package `rlas` to read and write las/laz file. `rlas` relies on `LASlib` the library developed by Martin Isenburg the creator of `lastools`. But `LASlib` is not `lastools` and is a Free and Open-Source (FOSS) project.

#### Why two different packages `rlas` and `lidR`. Will you merge them?

Actually I split them. It is easier to maintain and in doing so, other developers can read and write `las` and `laz` files in R with a dedicated package and without being forced to rely on the `lidR` package.
