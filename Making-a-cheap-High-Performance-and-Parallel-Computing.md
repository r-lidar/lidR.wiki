> **!! This page is a work in progress !!**

When I'm making relatively complex new algorithms that need to be tested and debugged on large dataset (above 1000 km²) I face a problem of computation time. When we run a function only once, we can wait for the output. But when we have to run the function again and again and again the computation time becomes a problem. We don't want to wait a full night to know if the function do works as expected... and another night to know if the bug fix works... Hopefully the `lidR` package have been designed, from the beginning (but never tested untils v2.1.3) to work on multiple machines.

In this tutorial we will build a cheap multi-machine HPC using my colleague computers. 

1. Remote machine set-up
2. Data set-up
3. Data tweak
4. Understand how it works

# Remote machine set-up

In my team we have several computers. There is my computer and my other old, computer with a broken screen (screens are useless to compute remotely). There is also Bob's and Alice's computers. They mainly write text and thus do not use intensively their computers. So I used their unexploited power of computation to spread my computations on 4 machines. This enable me to complete 6 hours computations in 1h30 (close to the lunch time).

**Note:** this works either on Windows, GNU/Linux or MacOS however the configuration on GNU/Linux takes few minutes while doing the same on Windows is more complex. So I'll describe the GNU/Linux set-up and provide links for other OSes.

In my department we are all connected under the same local network. So it is extremely easy to access a machine remotely as long as the machine is a ssh server. We need to install a ssh server on each machine. For Windows I suggest [this page](https://winscp.net/eng/docs/guide_windows_openssh_server) to start

```
sudo apt-get install ssh
```

Now to access each machine remotely we need their local IP address. For Windows I suggest [this page](https://javarevisited.blogspot.com/2011/09/find-hostname-from-ip-address-to.html).

```
hostname -I
```

Then try to connect to the machines remotely from the master machine to see if it works.

```
ssh bob@132.203.41.125
```

If you are able to connect to the machines remotely your are almost done. At this stage, it is not required but recommended, you can use a public RSA key to log automatically in each computer (see [this page](https://www.linode.com/docs/security/authentication/use-public-key-authentication-with-ssh/)

# Data set-up

On real HPC, each machine can access to data using a massively parallel file sharing system. On our cheap HPC each remote worker could access the data from the master worker but the transfer will pass through the local network and is likely to represent gigabytes of traffic. So in practice it is not workable. So instead we will copy the dataset on each machine. Each machine will access to the data from it own drive. Once each machine have a copy of the dataset we are done. We can use `remote` futures:

```r
library(lidR)
library(future)

plan(remote, workers = c("localhost", "jr@132.203.41.25", "bob@132.203.41.152", "alice@132.203.41.125"))

ctg = readLAScatalog("~/folder/LASfiles/")
metrics = grid_metric(ctg, .stdmetrics, 20)
```

And we are done!! We are computing on 4 different machines!

# Data tweak

```r
my_grid_metrics <- function(cl, func, res = 20, start = c(0,0), filter = NULL)
{
  if (!all(file.exists(cl@files)))
    cl@files = paste0("/home/alice/lidar/las/", basename(cl@files))

  if (!all(file.exists(cl@files)))
    cl@files = paste0("/home/bob/las/", basename(cl@files))

  if (!all(file.exists(cl@files)))
    cl@files = paste0("/home/jr/work/lidar/las/", basename(cl@files))

  las = readLAS(cl)
  if (is.empty(las)) return(NULL)
  return(grid_metrics(las, func, res, start, filter)
}
```

```r
plan(remote, workers = c("localhost", "jr@132.203.41.25", "bob@132.203.41.152", "alice@132.203.41.125))

ctg <- readLAScatalog("~/folder/LASfiles/")
metrics <- catalog_apply(ctg, my_grid_metrics, func = .stdmetrics, res = 20)
```

# Understand how it works

When processing a `LAScatalog` in parallel, either locally or remotely, the catalog is split into chunks. Each worker processes a chunk, when it is done it processes another chunk. What is sent to each worker is not a point cloud, but instead a tiny internal object named `LAScluster` that roughly contains ony the bounding box of the chunk and the files that need to be read to load the point cloud.

Consequently the bandwidth needed to send a workload to each worker is close to 0. This is also why the documentation of `catalog_apply()` mention that each user-defined function should start with `readLAS()`. Indeed each worker reads its own data.

Once a worker is done with one chunk the output is returned to the master worker. At this stage, depending on the size of the output it might be demanding for the network. `grid_*()` functions returns `Raster*` obejects so it is not a big deal. However, running `las*` functions that return `LAS` object might not be suitable.