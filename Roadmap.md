# The moseq2 project roadmap

## v0.3.0
- [ ] Implement a class-based/object-oriented architecture to the MoSeq repos to further refactor functionality; allowing for more data/functionality reuse, robust dataset management, and additional clarity to the results/outputs of each pipeline step.
- [ ] Implement support for point-tracking-based MoSeq behavior segmentation.
- [ ] Additional visualization functionalities to match all previously published MoSeq papers.
- [ ] Automatic detection and support for different camera inputs during extraction step.
- [ ] Optimized Dask use for big data processing steps.
- [ ] Additional model validation capabilities in the Jupyter Notebook. 

## v0.2.0

Updated repos are different version numbers from `0.3.0` -> `0.5.0`

Our goal with `v0.2.0` is to accomplish the following:

- [x] clean up the codebase: refactor functions to follow the DRY methodology
- [x] add function-level documentation to all moseq2 repositories (i.e., using docstrings)
- [x] incorporate API-level documentation into the `moseq2-docs` repository to allow users
with a programmatic background to better customize their data analysis workflow 
- [x] add a suite of tests to more comprehensively assess whether new changes to the codebase
won't break current MoSeq processing pipelines
- [x] add more functionality to the `moseq2-viz` API. This will allow users to do more with the
data coming out of the MoSeq2 pipeline.
- [ ] integrate tests across the different moseq repositories to make sure all codebases will
work in synchrony

## v0.1.3

- [x] **successfully merged into master!**
