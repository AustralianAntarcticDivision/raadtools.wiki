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

Once we have read a layer in we are squarely in the realm of the R raster package. The layer should have the "z-value" as the date of the data, and may be of one layer or more - we can ask for specific dates of data. 

```R
dts <- seq(as.Date("2020-01-01"), by = "5 days", length.out = 3)
readice_daily(dts)
readsst(dts)
```

Some layers have two variables (winds and currents for example have U and V components, the horizontal/meridional and vertical/zonal components of vectors). 

```R
readwind()
readwind(uonly = TRUE)   ## or vonly (U or V)
readcurr(magonly = TRUE) ## or dironly (magnitude or direction)
```

Because we can read layers as a function of date, we can do extraction of values at points in time. If we wanted the latest sea ice data for a given longitude, latitude, date-time we can use `extract()`. 

```R
d <- aurora[28:36, ] ## a few rows from a  data frame of longitude, latitude, date-time
head(d)

d$ice <- extract(readice_daily, d)
d$sst <- extract(readsst, d)

```

It doesn't matter what projection the grid is in, the extract method knows how to find that out and convert our longlat data to the right coordinate system. 





