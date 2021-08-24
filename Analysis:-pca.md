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

<!---
## Fitting PCA

Fit PCA to your extracted data to determine the principal components (PCs) that explain the largest possible variance in your dataset. The PCs should look smooth and well-defined. The PCs should explain >90% of the variance in the dataset using around 10 PCs. If this isn't the case, check out our [Wiki](https://github.com/dattalab/moseq2-app/wiki) for more information. If running PCA locally, progress can be monitored using the [dask server](https://localhost:8787/)

### Computing Model-Free Changepoints (Optional) 

This step can be used to determine a target syllable duration for the modeling step. Typically the distribution of change-point durations is smooth, left-skewed, and peak around 0.3 seconds. If that is not the case, check out our [Wiki](https://github.com/dattalab/moseq2-app/wiki) for more information.

__Note: the parameters below are configured for C57 mouse data, and have not been tested for other strains/species.__

-->


Train the PCA:

<img src="https://drive.google.com/uc?export=view&id=1lZ5CJfkvwOI_CRe6HdbqOHQX2fagT3eS">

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

<img src="https://drive.google.com/uc?export=view&id=1x13PqlFey8GbgiNjHU1OPHdYR2ITeFfd">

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

## CLI Instructions

The following operations are afforded by `moseq2-pca`:
 - Dimensionality Reduction: Fitting a PCA to to the extracted data to determine the pose trajectories,
  AKA Principal Components (PCs) that explain the largest possible percentage of the variance in your data. 
 - Computing Principal Component Scores: Applying the computed PCs onto the extracted data to output
  dimensionality reduced data points that will be used to train the ARHMM in the following pipeline step.
 - Computing Model-Free Changepoints: Computing the distribution of block durations of the behaviors
  as captured by the PC Scores. Primarily used to compare with your ARHMM model fits.

### Step 1: Train PCA
Once all of your recordings have been correctly extracted and aggregated into the `aggregate_results/` folder.
 Run the following command to fit the PCA.
 ```sh
# the following command reads data from aggregate_results/ and outputs pca.h5 in _pca/
moseq2-pca train-pca -i aggregate_results/ -o _pca/ 
```
 
Here's how things should look, 

[[https://github.com/dattalab/moseq2-docs/blob/master/media/tty/pca_training.gif]]

You should also see `pca_components.png` and `pca_scree.png` in `_pca` along with `pca.h5`, which stores the results of the computation.  Here's a typical example of the first 50 components,  

<img src="https://github.com/dattalab/moseq2-docs/blob/master/media/images/pca/pca_components.png" width="75%">  

And the corresponding scree plot,

<img src="https://github.com/dattalab/moseq2-docs/blob/master/media/images/pca/pca_scree.png" width="75%">

Note that running locally can be fairly slow, we typically run our PCA and modeling on
 [Google Compute Engine using Slurm](https://cloudplatform.googleblog.com/2018/03/easy-HPC-clusters-on-GCP-with-Slurm.html).
  If you have a GCE Slurm cluster running (or Slurm locally), you need to start the analysis from an interactive node, e.g.
  __Ensure to add the flag `--cluster-type slurm` in order to specify the cluster of choice.__

```bash
ssh $slurm_login_node # login to a slurm cluster
srun --pty --mem=30G -n 5 bash # open an interactive node
moseq2-pca train-pca -i aggregate_results/ -o _pca/ --cluster-type slurm
```

Upon completion a new folder, `_pca/`, will have been created containing the following files:
 -  `pca.h5`: HDF5 file that contains the principal components.
 - `pca.yaml`: YAML file that contains the configuration variables and metadata used to fit the PCA.
 - `pca_components.pdf/png`: Image containing a grid of 2D images representing each computed Principal Component.
 - `pca_scree.pdf/png`: Scree Plot that indicates the total number of computed PCs that explain 90% of the data. 

### Step 2: Compute PCA Scores

Now to *apply* the PC coefficients and retrieve the scores,
 run the following command in the same directory you ran `train-pca`,

```bash
moseq2-pca apply-pca
```

Upon completion, a `pca_scores.h5` file will be created in the same directory as the files generated from `train-pca`.

This command can also be run on Slurm using the same syntax as above.

### Step 3: Compute Model-Free Changepoints

Computing the Model-Free Changepoints of your dataset requires both the `pca.h5` and `pca_scores.h5` 
 to be successfully precomputed.
 
Run the following command to compute the Model-Free Changepoints captured by your Principal Components:
```sh
moseq2-pca compute-changepoints
```

Upon completion, you should have a few additional files in the `_pca/` folder that all begin with "changepoints_":
 - `changepoints.h5`: HDF5 file that contains the computed changepoints for each session used to
  produce the block duration distribution plot.
 - `changepoints_dist.pdf/png`: Images that contain the distribution of behavior block durations captured by the PCs.
 
The changepoint distribution is typically a left-skewed distribution that has a median block duration of ~0.3 seconds.
 Below is an example of an outputted changepoint distribution.
 
<img src="https://github.com/dattalab/moseq2-pca/blob/dev/media/CP_Ex.png" width=350 height=350>