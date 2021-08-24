So now that you've extracted some data, trained up the PC coefficients and computed the PC scores, let's model the data with AR-HMM.  If you're one directory up from a couple of extractions along with the PCA results, your directory structure might look like this,

```bash
.
├── _pca
│   ├── changepoints.h5
│   ├── changepoints_dist.pdf
│   ├── changepoints_dist.png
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
Adjust any of the parameters to control the model fitting, and run the cell. 

<img src="https://drive.google.com/uc?export=view&id=1XQ-ps_zIlkcM8nN2brx55xC70sAKeDt8">
<br>
<center>...</center>

## CLI Instructions

`moseq2-model` affords functionality for fitting different variations of ARHMMs to your input data.
 Listed below are the set of afforded models and their corresponding CLI flags (used to specify the model type):
 1. Non-Robust Single Transition Graph ARHMM: no flags.
 2. Non-Robust Separate Group Transition Graph ARHMM: `--separate-trans`
 3. Robust (t-distributed) Single Transition Graph ARHMM: `--robust`
 4. Robust (t-distributed) Separate Group Transition Graph ARHMM: `--robust --separate-trans`   

### Step 1: Train ARHMM

Below are examples on how to use each of the listed parameters above to train the different model types:

1. Non-Robust Single Transition Graph ARHMM
```bash
moseq2-model learn-model _pca/pca_scores.h5 model_dir/my_model.p
```

2. Non-Robust Separate Group Transition Graph ARHMM
```bash
moseq2-model learn-model _pca/pca_scores.h5 model_dir/my_model.p --separate-trans
```

3. Robust (t-distributed) Single Transition Graph ARHMM
```bash
moseq2-model learn-model _pca/pca_scores.h5 model_dir/my_model.p --robust
```

4. Robust (t-distributed) Separate Group Transition Graph ARHMM
```bash
moseq2-model learn-model _pca/pca_scores.h5 model_dir/my_model.p --robust --separate-trans
```

The arguments arguments specify where to find the PC scores and where to store the results,
 which in this case is a pickle file `model_dir/my_model.p`. When the model is done fitting, your results will be stored there.

**The most important free parameter is `kappa`, which corresponds to the
 model's prior probability distribution for outputted syllable durations. By default, kappa is 
 set to the total number of frames in the dataset**. 
 
Increasing the value of kappa will increase the outputted syllable durations by the model, and vice versa.

__Note that the model results have -5 prepended to the actual labels to account for the number of lags in the model.
 Thus, if you set `nlags` to `3` (the default value), and your data has 5 frames, you should see the following,__

```python
import joblib
results = joblib.load('my_model.p')
print(results['labels'])

[-5, -5, -5, 0, 0, 48, 57, 57] 
```