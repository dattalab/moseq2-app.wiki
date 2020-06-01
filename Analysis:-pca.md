Let's say you have extracted two sessions and you want to first compute the PC coefficients and then the PC scores.  First, navigate to one folder up from your two extractions,

```bash
.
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

Train the PCA:

[[https://github.com/dattalab/moseq2-app/blob/feat-refactor/media/train_pca_cell.png]]

Once complete, a new directory titled `_pca` will be created containing all your PCA data.
```
.
├── _pca/ **
├   ├── pca.h5 ** # pca model compressed file
├   ├── pca.yaml  ** # pca model YAML metadata file
├   ├── pca_components.png **
├   └── pca_scree.png **
├── aggregate_results/
├── config.yaml
├── moseq2-index.yaml
├── session_1/
└── session_2/

```

Compute the PCA Scores:

[[https://github.com/dattalab/moseq2-app/blob/feat-refactor/media/apply_pca_cell.png]]

Once complete, you will have a pca_scores file saved in your pca directory. (Example shown below)
```
.
├── _pca/
├   ├── pca.h5
├   ├── pca.yaml
├   ├── pca_scores.h5  ** # scores file
├   ├── pca_components.png
├   └── pca_scree.png
├── aggregate_results/
├── config.yaml
├── moseq2-index.yaml
├── session_1/
└── session_2/

```

Compute the Model-Free Changepoints:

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

`moseq2-pca` will recursively search for `results.h5` files, so you can organize your directories however you like, as long as you are at least one directory up from the extractions.  To compute the PC coefficients run,

`moseq2-pca train-pca`

Here's how things should look,

[[https://github.com/dattalab/moseq2-docs/blob/master/media/tty/pca_training.gif]]

You should also see `pca_components.png` and `pca_scree.png` in `_pca` along with `pca.h5`, which stores the results of the computation.  Here's a typical example of the first 50 components,  

<img src="https://github.com/dattalab/moseq2-docs/blob/master/media/images/pca/pca_components.png" width="75%">  

And the corresponding scree plot,

<img src="https://github.com/dattalab/moseq2-docs/blob/master/media/images/pca/pca_scree.png" width="75%">

Note that running locally can be fairly slow, we typically run our PCA and modeling on [Google Compute Engine using Slurm](https://cloudplatform.googleblog.com/2018/03/easy-HPC-clusters-on-GCP-with-Slurm.html).  If you have a GCE Slurm cluster running (or Slurm locally), you need to start the analysis from an interactive node, e.g.

```bash
ssh $slurm_login_node # login to a slurm cluster
srun --pty --mem=30G -n 5 bash # open an interactive node
moseq2-pca train-pca --cluster-type slurm --queue short --wall-time 01:00:00 --nworkers 30 --timeout 10
```

This will start 30 worker processes using the short queue (so 30 jobs).  It will wait 10 minutes to start the jobs, and then run with whatever workers have kicked off. **NOTE:** you may run into problems using slurm to compute PCA on your University's slurm cluster.  First, try increasing the amount of memory per worker (using the `--memory` option).  Second, try logging into the Dask dashboard (this will automatically start if you have bokeh installed prior to running the command), which is the infrastructure we use for parallelizing this calculation.  If neither of these work, you may need to work with your University's IT department to make sure things are working as expected.     

Now to *apply* the PC coefficients and retrieve the scores run the following in the same directory you run `train-pca`,

```bash
moseq2-pca apply-pca
```

You should see this, 

[[https://github.com/dattalab/moseq2-docs/blob/master/media/tty/pca_apply.gif]]

This command can also be run on Slurm using the same syntax as above.
