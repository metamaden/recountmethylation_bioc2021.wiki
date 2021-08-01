The [`recountmethylation`](https://bioconductor.org/packages/release/bioc/html/recountmethylation.html) Bioconductor library supports access and analysis of large compilations of public DNAm array data from NCBI's Gene Expression Omnibus (GEO) repository ([*URL: https://www.ncbi.nlm.nih.gov/geo/*](https://www.ncbi.nlm.nih.gov/geo/)). 

Support for compilation access takes the form of the `getdb` function set, which allows for compilations of either the `HM450k` or `EPIC` platform to be downloaded. The `getrg()` function allows subsets of the `h5 rg` datasets to be converted into `RGChannelSet` objects. The `gds_idat2rg()` function allows raw sample data, in the form of paired "IDAT" files, to be downloaded from GEO/GDS and loaded into a new `RGChannelSet` in memory.

After deciding on your DNAm array platform of interest (e.g. either HM450k, EPIC, or both), you can decide which data compilation to download from the server ([*URL: https://recount.bio/data/*](https://recount.bio/data/)). The `recountmethylation` compilations include one of 2 types of data format; either `HDF5`/`h5` or `HDF5-SummarizedExperiment`/`h5se`. R/Bioconductor users should use the `h5se` objects, which use `DelayedArray` technology for rapid queries and caching. Non-R users should access `h5` dataset files with their `HDF5`-supporting library of choice. Next, determine whether you need the raw data or normalized data. The raw data includes red/green signals as `RGChannelSet`/`rg` objects, or the `MethylSet`/`gm` objects, whereas the normalized data includes the `GenomicRatioSet`/`gr` objects.


# Precendence for this work

## Previous compilations

Maramal-aid (Lowe & Rakyan 2013) -- maintained from 2013, an initial compilation combining HM27k and HM450k samples from GEO

* Note the package is being actively maintained -- [this presentation](https://bioconductor.org/packages/release/bioc/vignettes/DelayedArray/inst/doc/03-DelayedArray_HDF5Array_update.pdf) describes a recent update

* See the [Bioc2020 workshop](https://www.youtube.com/watch?v=Ew_3RdtszBs) by Pete Hickey

* Implemented in [`HDF5Array`](http://bioconductor.org/packages/release/bioc/html/HDF5Array.html) library

* Support for `DelayedArray` objects is increasing but not ubiquitous, meaning occasional workarounds are needed (see cheatsheet).

# What we've done

Manuscript

* NAR GAB -- versions of these analyses are reproduced in package [Data Analyses vignette.](https://www.bioconductor.org/packages/devel/bioc/vignettes/recountmethylation/inst/doc/recountmethylation_data_analyses.html)

Previous data freezes

* (March 2019) 35,360 HM450K samples

* (November 2020) 62,000+ samples; 51,000 HM450k + 12,000 EPIC

# What we're working towards

Empowering every researcher to maintain their own, custom, data synchronizations

* [`recountmethylation_instance`](https://github.com/metamaden/recountmethylation_instance) -- Snakemake workflow implementing the server and pipeline to produce the full data compilations

