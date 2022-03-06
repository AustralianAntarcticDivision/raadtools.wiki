The raadtools package provides convenient read access to a number of remote sensing products. We'll use two examples, the southern ocean NSIDC sea ice concentration, and the NOAA Optimally Interpolated Sea Surface Temperature (SST) products. 

If you see any problems with any of the following steps contact the person who provided access to raadtools for you. :)

Load and attach the raadtools package, there should be a message about links to the file paths of the data library. 

```R
library(raadtools)
```


Now, read the latest sea ice and the latest SST layers. 

```R
(ice <- readice_daily())

(sst <- readsst())
```

These are daily products, and should be closely up to date with the current date. The default is to read the latest available layer, to see the earliest layer use `readice_daily(latest = FALSE)` or `readsst(latest = FALSE)`. 

These patterns apply in common to many of the `read*` functions in the raadtools package. 


