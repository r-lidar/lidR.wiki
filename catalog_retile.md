> Document updated on June 8th and up-to-date with `lidR v1.6.0`

The function `catalog_retile` supersede the function [[catalog_reshape]] being more flexible. As its name indicates this tools allows the user to reshape a set of files.

## A simple retile case

Splits the file(s) of a catalog into several output files larger or smaller than original ones. First we build a catalog from the original folder.

```r
ctg = catalog("/path/to/als/dataset")
plot(ctg)
```
<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalogretile.png" width="500">

Then we set the catalog generic processing options. To split the catalog into smaller tiles (e.g. 500 by 500 meters) we set the tile size to 500. We don't want any buffer so we set the buffer to 0.

```r
tilling_size(ctg) = 500
buffer(ctg) = 0
```

Considering that the retile process in entirely streamed and has an almost null memory footprint we case easily and safely process it using multiple cores.

```r
cores(ctg) = 4
```

However, one must also consider that the retile process consists exclusively in reading and writing files. This is a task that is hardly parallelized on an hard drive disk (HDD). On a solid states drive (SSD) that makes more sense but the gains of a multi-core processing is probably not as significant as you may expect.

Once all the option were set, we can process the catalog. Here the output folder is `/path/to/als/new_dataset` and the output files will be named using the `prefix` string with a number automatically added. Here the new files will be named `tile_1.las`, `tiles_2.las`, `tiles_3.las`, and so on.

```r
new_ctg = catalog(ctg, "/path/to/als/new_dataset", "tile_")
```

Before running the process, the function displays how the catalog will be re-tiled and asks the user if the new pattern is OK.

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catlogretiledproposal.png" width="500">

```
This is how the catalog will be reshaped. Do you want to continue?
1: yes
2: no

Selection:
```

Then the retiling begins. This may takes time. The function `catalog_reshape` returns a new `LAScatalog`.

```
plot(new_ctg)
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catalogretiled.png" width="500">

## Add a buffer around existing tiles

This is almost the same than for the previous example. The only difference is the processing options. We want to extend each existing file so we need to process the catalog by file and this time we do want a buffer.

```r
ctg = catalog("/path/to/als/dataset")
plot(ctg)

by_file(ctg) = TRUE
buffer(ctg) = 50

new_ctg = catalog(ctg, "/path/to/als/new_dataset", "tile_")
plot(new_ctg)
```

<img src="https://imgur.com/2LLsMrM.png" width="500">

Be careful in that case, `lidR` don't like buffered tiles. This might be useful to process data in other softwares but `lidR` manage the buffer internally and never needs buffered tiles.

## Remove a buffer around existing tiles

Following the previous examples, removing the buffer of buffered tile is easy. You simply have to set a negative buffer. The drawback is that your dataset may be slightly cropped on external borders.

```r
ctg = catalog("/path/to/als/dataset")
plot(ctg)

by_file(ctg) = TRUE
buffer(ctg) = -50

new_ctg = catalog(ctg, "/path/to/als/new_dataset", "tile_")
```

## Retile and bufferize

```r
ctg = catalog("/path/to/als/dataset")
plot(ctg)

by_file(ctg) = FALSE
tiling_size(ctg) = 500
buffer(ctg) = 50

new_ctg = catalog(ctg, "/path/to/als/new_dataset", "tile_")
```

## Limitations

This function works only if the original tiles are aligned and entirely buffered. For example with a catalog that contains non constant overlaps, partial buffer and shifts between tiles there is no way to properly retiles the catalog.

<img src="https://imgur.com/rACTjUW.png" width="600">

Also one may understand that a tile is never exactly the size it is expected to be. For example 1 km tiles are likely to be actually 1 km wide minus 1 or 2 cm because the extent of the files is based on the content (discrete points). This, in addition to the discrete nature of the representation of a number in a computer lead to the fact that few inaccuracies may appear. For example a buffering followed by an unbuffering of a catalog do not necessarily allows to recreate the original dataset. Few points may be lost on the very edge of the tiles (from my tests the order of magnitude is 0.005%). I can't see any trivial solution to this (minor) issue.