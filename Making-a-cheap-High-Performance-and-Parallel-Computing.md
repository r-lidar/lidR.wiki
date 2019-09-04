> **!! This page is a work in progress !!**

When I'm making relatively complex new algorithms that need to be tested and debugged on large dataset (above 1000 km²) I face a problem of computation time. When we run a function only once, we can wait for the output. But when we have to run the function again and again and again the computation time becomes a problem. We don't want to wait a full night to know if the function works well. Hopefully the `lidR` package have been designed from the beginning to work on multiple machine.

In this tutorial we will build a cheap multi-machine HPC using our colleague computers. I will present the full set-up for GNU/Linux users but similar set-up on Windows should works as well. The difference is that I can set-up an cheap HPC on Linux in 10 minutes but it is likely to be headlock on Windows. 

1. Remote machine set-up
2. Data set-up
3. Data tweak
4. Understand how it works

# Remote machine set-up

In my team we have four computers.There is my computer and my other old computer with a broken screen (but screens are useless to compute remotely). There is also Bob's computer. Bob mainly writes text and thus does not use intensively his computer. These is also Alice's computer that is mainly use for emails and simple computation and thus does not used intensively. So I used their power of computation to spread the computations on 4 machines. This enable me to complete 6 hours computations in 1h30 (close to the lunch time).

This works either on Windows GNU/Linux or MacOS however the configuration on GNU/Linux takes 5 minutes while doing the same on Windows is more complex. So I'll describe the GNU/Linux set-up and provide links for other OS.

In my department we are all connected under the same local network. So it is extremely easy to access a machine remotely as long as the machine is a ssh server (which the case by default on GNU/Linux). For Windows I suggest [this page](https://winscp.net/eng/docs/guide_windows_openssh_server) to start.

Install a ssh server on each machine. For Windows I suggest [this page](https://winscp.net/eng/docs/guide_windows_openssh_server).

```
sudo apt-get install ssh
```

On each machine get the local IP. For Windows I suggest [this page](https://javarevisited.blogspot.com/2011/09/find-hostname-from-ip-address-to.html).

```
hostname -I
```

Then try to connect to the machines remotely from the master machine to see if it works.

```
ssh bob@132.203.41.125
```

If you are able to connect to the machines remotely your are almost done

# Data set-up

On real HPC each machine can access to data using a massively parallel file sharing system. On our cheap HPC each remote worker could access the data from the master worker but the transfer will pass through the local network. So instead we will copy the dataset on each computer. One each machine have a copy of the dataset we are done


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



