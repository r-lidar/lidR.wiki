> Document updated on June 8th 2018 and up-to-date with `lidR v1.6.0`

The function `catalog_retile` supersedes the function [[catalog_reshape]], and is more flexible. As the name indicates, this tools allows the user to reshape a set of files.

## A simple retile case

In this example we will split the files of a catalog into several output files smaller (or larger) than the original ones. First we build a `LAScatalog` from the original folder.

```r
ctg = catalog("/path/to/als/dataset")
plot(ctg)
```
<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/CATALOG/catalog_retile_reference.png" width="500">

Then we set the catalog generic processing options. To split the catalog into smaller tiles (e.g. 500 by 500 meters) we set the processing tile size to 500. We don't want a buffer so we set the buffer to 0.

```r
tiling_size(ctg) = 500
buffer(ctg) = 0
```

Considering that the retile process is entirely streamed and has an almost null memory footprint we can easily and safely process it using multiple cores.

```r
cores(ctg) = 4
```

However, one must also consider that the retile process consists exclusively of reading and writing files. This is a task that is difficult to parallelize on a hard drive disk (HDD). On a solid state drive (SSD) this makes more sense but the gains of multi-core processing are probably not as significant as you may expect.

Once all the options are set, we can process the catalog. Here the output folder is `/path/to/als/new_dataset` and the output files will be named using the `prefix` string with a number automatically added. The new files will be named `tile_001.las`, `tiles_002.las`, `tiles_003.las`, and so on.

```r
new_ctg = catalog_retile(ctg, "/path/to/als/new_dataset", "tile_")
```

Before running the process, the function displays how the catalog will be retiled and asks the user if the new pattern is OK.

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/gh-pages/images/catlogretiledproposal.png" width="500">

```
This is how the catalog will be reshaped. Do you want to continue?
1: yes
2: no

Selection:
```

Then the retiling process begins. This may takes time depending on the I/O formats (las/laz), the file size (point density) and the point indexation (presence of lax files). The function `catalog_retile` returns a new `LAScatalog`.

```
plot(new_ctg)
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/CATALOG/catalog_retile_retiled.png" width="500">

## Add a buffer around existing tiles

`catalog_retile` relies on the generic `lidR` internal catalog processing tool. Changing a few processing options enables tiles to be bufferized. We want to extend each existing file so we need to process the catalog by file and this time we do want a buffer.

```r
ctg = catalog("/path/to/als/dataset")
plot(ctg)

by_file(ctg) = TRUE
buffer(ctg) = 50
cores(ctg) = 4

new_ctg = catalog_retile(ctg, "/path/to/als/new_dataset", "tile_")
plot(new_ctg)
```

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/CATALOG/catalog_retiled_with_buffer.png" width="500">

Be careful in this case, `lidR` does not like buffered tiles. This might be useful for processing data in other software but `lidR` manages the buffer internally and never needs buffered tiles.

## Remove a buffer around existing tiles

Following the previous examples, removing the buffer of buffered tile is easy. You simply have to set a negative buffer. The drawback is that your dataset may be slightly cropped on the external borders.

```r
ctg = catalog("/path/to/als/dataset")
plot(ctg)

by_file(ctg) = TRUE
buffer(ctg) = -50
cores(ctg) = 4

new_ctg = catalog_retile(ctg, "/path/to/als/new_dataset", "tile_")
```

## Retile and bufferize

```r
ctg = catalog("/path/to/als/dataset")
plot(ctg)

by_file(ctg) = FALSE
tiling_size(ctg) = 500
buffer(ctg) = 50

new_ctg = catalog_retile(ctg, "/path/to/als/new_dataset", "tile_")
```

## Limitations

### Removing the buffer on non-aligned tiles

Removing a buffer around existing tiles works only if the original tiles are aligned and entirely buffered. For example, with a catalog that contains non-constant overlaps, a partial buffer and shifts between tiles, there is no way to properly retile the catalog.

<img src="https://raw.githubusercontent.com/Jean-Romain/lidR/master/others/CATALOG/catalog_retile_werror.png" width="600">

`catalog_retile` used with a negative buffer is actually simply like a "crop" on the tiles.

### Reversibility of add and remove buffer

One must understand that a tile is never exactly the size it is expected to be. For example, 1 km tiles are likely to be actually 1 km wide minus 1 or 2 cm because the extent of the files is based on the content i.e. discrete points that do not have the courtesy to fall at exact coordinates. This leads to the fact that a few inaccuracies may appear. For example a 20 m tile buffering followed by a 20 m tile un-buffering of a catalog does not necessarily allow users to re-create the original dataset. A few points may have been lost on the very edge of the tiles. This is because the actual buffer added around each tile may or may not be 20 m. It is actually likely to be something like 19.99 m depending on the point density. Then, removing back 20 m of data, we started with a 9999.99 m file, and we get at the end a 9999.98 m files. And we have lost the 100 points (for example) that belong in the tiny 1 cm lost.

From my tests using 700 x 700 m² files with 4 pts/m² the loss was approximately 0.005%. I can't see any trivial solution to this (minor) issue without flagging the buffered points. Due to the internal mechanism that drives the catalog processing, this is not possible with `catalog_retile` because the points are not loaded at the R level.