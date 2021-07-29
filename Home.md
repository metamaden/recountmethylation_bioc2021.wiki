
# Precendence for this work

## Previous compilations

Maramal-aid (Lowe & Rakyan 2013) -- maintained from 2013, an initial compilation combining HM27k and HM450k samples from GEO

## Data structures of interest

`HDF5` -- Hierarchical database format 5, technology provided by the [HDF group](https://www.hdfgroup.org/solutions/hdf5/)

[`Summarized Experiment`](https://bioconductor.org/packages/release/bioc/html/SummarizedExperiment.html) -- multifaceted data structure for genomics & bioinformatics. The package page has an excellent introductory [vignette](https://bioconductor.org/packages/release/bioc/vignettes/SummarizedExperiment/inst/doc/SummarizedExperiment.html)

[`DelayedArray`](https://bioconductor.org/packages/release/bioc/html/DelayedArray.html) -- technology for R environments, using caching with SE and HDF5 to limit memory footprints of large datasets, promote rapid queries, enable pipes between data sources, etc.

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

