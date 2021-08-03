# Vignettes

## Working with DNAm array datasets in R

* [*The minfi User’s Guide*](https://bioconductor.org/packages/release/bioc/vignettes/minfi/inst/doc/minfi.html) -- (authors: Kasper D. Hansen and Jean-Phillipe Fortin) How to preprocess and analyze DNAm array data using the `minfi` library.

* [*User’s Guide (`recountmethylation`)*](https://bioconductor.org/packages/release/bioc/vignettes/recountmethylation/inst/doc/recountmethylation_users_guide.html) -- (Author: Sean Maden) Summary of the content and use of the `recountmethylation` data compilations, including small examples and troubleshooting.

* [*Data Analyses (`recountmethylation`)*](https://bioconductor.org/packages/release/bioc/vignettes/recountmethylation/inst/doc/recountmethylation_data_analyses.html) -- (Author: Sean Maden) Example analyses using compiled DNAm and harmonized sample metadata.

## Background about key data structures for R users

* [*SummarizedExperiment for Coordinating Experimental Assays, Samples, and Regions of Interest*](https://bioconductor.org/packages/release/bioc/vignettes/SummarizedExperiment/inst/doc/SummarizedExperiment.html) -- (authors: Martin Morgan, Valerie Obenchain, Jim Hester, Hervé Pagès) Introduction to `SummarizedExperiment` container and its use.

* [*Effectively using the DelayedArray framework to support the analysis of large datasets*](https://petehaitch.github.io/BioC2020_DelayedArray_workshop/articles/Effectively_using_the_DelayedArray_framework_for_users.html) -- (author: Peter Hickey) Materials and vignette for a Bioc2020 workshop showing how to implement `DelayedArray`.

* [*Implementing A DelayedArray Backend*](https://bioconductor.org/packages/release/bioc/vignettes/DelayedArray/inst/doc/02-Implementing_a_backend.html) -- (author: Herve Pages) Detailed dive into how `DelayedArray` is implemented in practice.

# Presentations and lectures

## Working with `DelayedArray`-backed data objects

* [*The DelayedArray Framework to Support the Analysis of Large Datasets*](https://www.youtube.com/watch?v=0x7Q4oyM7uA&t=22s) -- (presenter: Peter Hickey) This workshop will teach the fundamental concepts underlying the DelayedArray framework and related infrastructure. It is intended for package developers who want to learn how to use the DelayedArray framework to support the analysis of large datasets, particularly through the use of on-disk data storage. The first part of the workshop will provide an overview of the DelayedArray infrastructure and introduce computing on DelayedArray objects using delayed operations and block-processing. The second part of the workshop will present strategies for adding support for DelayedArray to an existing package and extending the DelayedArray framework. Students can expect a mixture of lecture and question-and-answer session to teach the fundamental concepts. There will be plenty of examples to illustrate common design patterns for writing performant code, although we will not be writing much code during the workshop.

* [*Working with large arrays in R*](https://bioconductor.org/packages/release/bioc/vignettes/DelayedArray/inst/doc/01-Working_with_large_arrays.pdf) -- (presenter: Herve Pages) Introduction to `DelayedArray` objects and best practices.

* [*`DelayedArray` / `HDF5Array` update*](https://bioconductor.org/packages/release/bioc/vignettes/DelayedArray/inst/doc/03-DelayedArray_HDF5Array_update.pdf) -- (presenter: Herve Pages) Overview of updates and new features for `DelayedArray` objects.

## Resources for genomic data and annotations in Bioconductor

* [*Public data resources in Bioconductor*](https://www.youtube.com/watch?v=wxY1I08Fz2o&list=PLdl4u5ZRDMQSENJBo6k_wcA27gtydm-bz&index=4) -- (presenters: Levi Waldron, Sean Davis, Benjamin Haibe-Kains) The goal of this workshop is to introduce Bioconductor packages for finding, accessing, and using large-scale public data resources including the Gene Expression Omnibus, Sequence Read Archive, the Genomic Data Commons, and Bioconductor-hosted curated data resources for metagenomics, pharmacogenomics, and The Cancer Genome Atlas.

* [*Introduction to Bioconductor annotation resources*](https://www.youtube.com/watch?v=QKGwf8pKb6A&list=PLdl4u5ZRDMQSENJBo6k_wcA27gtydm-bz&index=9) -- (presenters: James W. MacDonald, Lori Shepherd) There are various annotation packages provided by the Bioconductor project that can be used to incorporate additional information to results from high-throughput experiments. This can be as simple as mapping Ensembl IDs to corresponding HUGO gene symbols, to much more complex queries involving multiple data sources. In this workshop we will cover the various classes of annotation packages, what they contain, and how to use them efficiently.

## Extensions to the `SummarizedExperiment` class/container

* [*MultiAssayExperiment and curatedTCGAData*](https://www.youtube.com/watch?v=Vh0hVVUKKFM&t=1635s) -- (presenter: Marcel Ramos) This workshop demonstrates the leveraging of public multi-omics databases, such as cBioPortal and The Cancer Genome Atlas (TCGA), through the use of the `cBioPortalData` and `curatedTCGAData` experiment data packages. It provides users with the basics of data management, using the `MultiAssayExperiment` data class and the `TCGAutils` utility package, and example analyses of multiple assays associated with a single set of biological specimens. In addition to providing a basic overview of key data classes, such as `MultiAssayExperiment` and `RaggedExperiment`, this workshop intends to provide an overview of `cBioPortalData` and `curatedTCGAData` experiment data packages and `TCGAutils` functionality aimed at enhancing the ease-of-use of TCGA data.