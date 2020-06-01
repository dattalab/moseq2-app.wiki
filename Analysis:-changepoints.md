Model-free changepoints, which are used to compare with your model fits, are computed with the [MoSeq2-pca](https://github.com/dattalab/moseq2-pca) package.  Let's say you are in the directory above a couple of extractions,

```bash
.
├── _pca
│   ├── pca.h5
│   ├── pca.yaml
│   ├── pca_components.pdf
│   ├── pca_components.png
│   ├── pca_scores.h5
│   ├── pca_scree.pdf
│   └── pca_scree.png
├── session_20180503101758
│   ├── depth.dat
│   ├── depth_ts.txt
│   ├── metadata.json
│   ├── proc
│   │   ├── bground.tiff
│   │   ├── first_frame.tiff
│   │   ├── results_00.h5
│   │   ├── results_00.mp4
│   │   ├── results_00.yaml
│   │   └── roi_00.tiff
│   ├── rgb.mp4
│   └── rgb_ts.txt
└── session_20180503112433
    ├── depth.dat
    ├── depth_ts.txt
    ├── metadata.json
    ├── proc
    │   ├── bground.tiff
    │   ├── first_frame.tiff
    │   ├── results_00.h5
    │   ├── results_00.mp4
    │   ├── results_00.yaml
    │   └── roi_00.tiff
    ├── rgb.mp4
    └── rgb_ts.txt
```
## Jupyter Instructions

[[https://github.com/dattalab/moseq2-app/blob/feat-refactor/media/compute_cp_cell.png]]

The changepoints plot will be generated and saved in the pca directory (example below).

```
.
├── _pca/ 
├   ├── pca.h5
├   ├── pca_scores.h5
├   ...
├   └── changepoints_dist.png **
├── aggregate_results/ 
├── config.yaml
├── moseq2-index.yaml
├── session_1/
└── session_2/
```



## CLI Instructions

Run the following,

```bash
moseq2-pca compute-changepoints
```

At the end of the computation you should have a few additional files in the `_pca` folder that all begin with `changepoints`.  

```bash
.
├── _pca
│   ├── changepoints.h5
│   ├── changepoints_dist.pdf
│   ├── changepoints_dist.png
```

The images should have a plot of the changepoints distribution, which may look like this,

<img src="https://github.com/dattalab/moseq2-docs/blob/master/media/images/pca/changepoints_dist.png" width="70%">

`changepoints.h5` contains the data used to calculate this distribution.    