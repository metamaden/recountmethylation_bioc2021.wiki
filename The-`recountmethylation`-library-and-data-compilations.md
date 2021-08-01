The [`recountmethylation`](https://bioconductor.org/packages/release/bioc/html/recountmethylation.html) Bioconductor library supports access and analysis of large compilations of public DNAm array data from NCBI's Gene Expression Omnibus/GEO DataSets (GEO/GDS) repository ([*URL: https://www.ncbi.nlm.nih.gov/geo/*](https://www.ncbi.nlm.nih.gov/geo/)). 

Support for compilation access takes the form of the `getdb` function set, which allows for compilations of either the [HM450k](https://www.illumina.com/content/dam/illumina-marketing/documents/products/datasheets/datasheet_humanmethylation450.pdf) or [EPIC](https://support.illumina.com/array/array_kits/infinium-methylationepic-beadchip-kit/downloads.html) platform to be downloaded. The `getrg()` function allows subsets of the `h5 rg` datasets to be converted into `RGChannelSet` objects. The `gds_idat2rg()` function allows raw sample data, in the form of paired "IDAT" files, to be downloaded from GEO/GDS and loaded into a new `RGChannelSet` in memory.

# Determine which data compilation to download

After deciding on your DNAm array platform of interest (e.g. either HM450k, EPIC, or both), you can decide which data compilation to download from the server ([*URL: https://recount.bio/data/*](https://recount.bio/data/)). The `recountmethylation` compilations include one of 2 types of data format; either `HDF5`/`h5` or `HDF5-SummarizedExperiment`/`h5se`. R/Bioconductor users should use the `h5se` objects, which use `DelayedArray` technology for rapid queries and caching. Non-R users should access `h5` dataset files with their `HDF5`-supporting library of choice. Next, determine whether you need the raw data or normalized data. The raw data includes red/green signals as `RGChannelSet`/`rg` objects, or the `MethylSet`/`gm` objects, whereas the normalized data includes the `GenomicRatioSet`/`gr` objects. 

The decision tree, below, depicts how to determine which data compilation file type to download:

![data-decision-diagram](https://github.com/metamaden/recountmethylation_bioc2021/blob/main/images/data-decision-tree.jpeg)

# What's next

I'm developing a Snakemake workflow, called [`recountmethylation_instance`](https://github.com/metamaden/recountmethylation_instance), to allow any epigenetics researcher to create their own *de novo* data freezes. The resource additionally supports data synchronization, that is repeated ingest of new samples as they become available in GEO. This approach is more sustainable and useful than comprehensive data freezes, as researchers will be able to target their samples of interest and process the DNAm and metadata to their preferences.

The `recountmethylation_instance` workflow features an improved and automated method to learn metadata from Regular Expression rules. To download and manage sample IDATs and experiment SOFT files from GEO, the workflow uses our [`recountmethylation.server`](https://github.com/metamaden/recountmethylation_server) Python library. To then harmonize and compile the DNAm array data and metadata into `h5` and `h5se` formats, our [`recountmethylation.pipeline`](https://github.com/metamaden/recountmethylation.pipeline) R resource is used. The workflow currently handles DNAm array data from either the HM450k or EPIC platform.

* [`recountmethylation_instance`](https://github.com/metamaden/recountmethylation_instance) -- Snakemake workflow implementing the server and pipeline to produce the full data compilations

# Citation

* Sean K Maden, Reid F Thompson, Kasper D Hansen, Abhinav Nellore, *Human methylome variation across Infinium 450K data on the Gene Expression Omnibus*, NAR Genomics and Bioinformatics, Volume 3, Issue 2, June 2021, lqab025, [https://doi.org/10.1093/nargab/lqab025](https://doi.org/10.1093/nargab/lqab025)

<p style="text-align:center;"><img src="https://github.com/metamaden/recountmethylation_bioc2021/blob/main/images/remeth_hexsticker.jpg" alt="recountmethylation hexsticker" class="center" width="200"/></p>