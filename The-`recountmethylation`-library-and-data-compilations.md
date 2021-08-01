The [`recountmethylation`](https://bioconductor.org/packages/release/bioc/html/recountmethylation.html) Bioconductor library supports access and analysis of large compilations of public DNAm array data from NCBI's Gene Expression Omnibus/GEO DataSets (GEO/GDS) repository ([*URL: https://www.ncbi.nlm.nih.gov/geo/*](https://www.ncbi.nlm.nih.gov/geo/)). 

Support for compilation access takes the form of the `getdb` function set, which allows for compilations of either the `HM450k` or `EPIC` platform to be downloaded. The `getrg()` function allows subsets of the `h5 rg` datasets to be converted into `RGChannelSet` objects. The `gds_idat2rg()` function allows raw sample data, in the form of paired "IDAT" files, to be downloaded from GEO/GDS and loaded into a new `RGChannelSet` in memory.

# Determine which data compilation to download

After deciding on your DNAm array platform of interest (e.g. either HM450k, EPIC, or both), you can decide which data compilation to download from the server ([*URL: https://recount.bio/data/*](https://recount.bio/data/)). The `recountmethylation` compilations include one of 2 types of data format; either `HDF5`/`h5` or `HDF5-SummarizedExperiment`/`h5se`. R/Bioconductor users should use the `h5se` objects, which use `DelayedArray` technology for rapid queries and caching. Non-R users should access `h5` dataset files with their `HDF5`-supporting library of choice. Next, determine whether you need the raw data or normalized data. The raw data includes red/green signals as `RGChannelSet`/`rg` objects, or the `MethylSet`/`gm` objects, whereas the normalized data includes the `GenomicRatioSet`/`gr` objects.

# Data compilation history

* Marmal-aid (2013) -- HM450k/HM27k dataset.

* `recountmethylation`, March 2019 -- ~35,360 HM450k samples

* `recountmethylation`, November 2020 -- ~62,000 samples, including ~51,000 HM450k and ~12,000 EPIC



* NAR GAB -- versions of these analyses are reproduced in package [Data Analyses vignette.](https://www.bioconductor.org/packages/devel/bioc/vignettes/recountmethylation/inst/doc/recountmethylation_data_analyses.html)

# What's next

I've developed a Snakemake workflow, called `recountmethylation_instance`, to allow any epigenetics researcher to create their own *de novo* data freeze, and to use automation to repeatedly ingest new samples into data compilations over time. This workflow features an improved and automated method to learn metadata from Regular Expression rules, and makes use of the [`recountmethylation.server`](https://github.com/metamaden/recountmethylation_server) (Python) and [`recountmethylation.pipeline`](https://github.com/metamaden/recountmethylation.pipeline) (R) resources to download, manager, harmonize, and compile public DNAm array data from either the HM450k or EPIC platform. This approach is more sustainable and useful than comprehensive data freezes, as researchers will be able to target their samples of interest and process the DNAm and metadata to their preferences.

* [`recountmethylation_instance`](https://github.com/metamaden/recountmethylation_instance) -- Snakemake workflow implementing the server and pipeline to produce the full data compilations

