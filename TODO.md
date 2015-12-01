## TODO

TODISCUSS list - for December 2015 hack day

* fix temp file problem with read (drop u/v for mag/dir, don't stack/brick for single time slice)
* establish data_local/ properly to maintain "orphans" like ACCfronts.nc, Arrigo prod etc. 
* update raadtools to search only in data/
* expose user control on file search ??
* install daily L4 SST from GHRSST
* list all current machines known to use the collection, update the RDSI mount to use a different root path 
* prototype a "read_imos" function, can we have this cache sensibly? 
* outline generalization of oceandata search (can we regex 2015 or later for example?)
* establish archive of old files, including weekly Aviso and HDF4 L3Bin
