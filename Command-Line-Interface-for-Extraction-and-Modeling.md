# Overview
Besides the Juypter notebooks, MoSeq also offers a series of Command Line Interface (CLI) tool. You can access a short description of the tool by running `moseq2-extract --help`, `moseq2-pca --help`, `moseq2-model --help` and `moseq2-model --help`in the Terminal.

<!---we need some overview write up for the CLI, check the doc strings, update them and regenerate the documenations-->
# Project Setup
### Currently Supported Depth File Extensions
The currently accepted depth data extensions are:
- `.dat` (raw depth files from our kinect2 data acquisition software)
- `.tar.gz` (compressed depth files from our kinect2 data acquisition software)
- `.avi` (compressed depth files from the `moseq2-extract` command line interface)
- `.mkv` (generated from Microsoft's recording software for the Azure Kinect)

**We recommend recording more than 10 hours of depth video (~1 million frames at 30 frames per second) to ensure quality MoSeq models**

### Directory Structure
Each MoSeq project is contained within a base directory. To better organize the extraction, modeling and analysis results, you can copy the MoSeq notebooks to the base directory. At this stage, the base directory should contain **separate subfolders** for each depth recording session, as shown below:

```
.                   ** current working directory
└── <base_dir>/     ** base directory with all depth recordings
    ├── session_1/  ** - the folder containing all of a single session's data
    ├   ├── depth.dat        # depth data - the recording itself
    ├   ├── depth_ts.txt     # timestamps - csv/txt file of the frame timestamps
    ├   └── metadata.json    # metadata - json file that contains the rodent's info (group, subjectName, etc.)
    ...
    ├── session_n/ **
    ├   ├── depth.dat
    ├   ├── depth_ts.txt
    └── └── metadata.json

```

__Note: if your data was acquired using an Azure Kinect, you will not have `depth_ts.txt` or `metadata.json` in your session subfolders. MoSeq will automatically generate the necessary files.__ The directory structure would be the following:
```
.
└── Data_Directory/
    ├── session_1/ ** - the folder containing all of a single session's data
    ├   └── session_1.mkv    # depth data - the recording itself
    ...
    ├── session_n/ **
    └── └── session_n.mkv
    
```
# Raw Data Extraction

## CLI Instructions

Extraction and alignment of the mouse from raw depth videos is done using the
 [MoSeq2-extract library](https://github.com/dattalab/moseq2-extract).
 The CLI usage patterns are available via passing `--help` on the command line.  
 To see all the available commands,

```sh
moseq2-extract --help
```

Then to see the options available for each command, e.g.,

```sh
moseq2-extract extract --help
```

### Step 1: Generate a Configuration File: `config.yaml`
The configuration file contains all the configurable parameters that will be used throughout the entire MoSeq pipeline.
The `config.yaml` file can be passed to most MoSeq2 CLI commands to override any default parameters with the values
contained within the `config.yaml`.

To generate the initial default `config.yaml` file, run the following command:
```sh
moseq2-extract generate-config # generates a config.yaml file in the current directory
```
Or, to generate the `config.yaml` in a specified location pass the `-o` flag.
```sh
moseq2-extract generate-config -o ./subfolder/config.yaml # generates a config.yaml file in provided subfolder (if it exists)
```

### Step 2: Download the Flip Classifier
MoSeq2 uses a Random Forest flip classifier to guarantee that the mouse's nose is always pointed to the right
 after cropping and rotationally aligning the depth videos. The flip classifiers we provide are trained 
 for experiments run with C57BL/6 mice using Kinect v2 depth cameras.
 
To download a pre-trained flip classifier, run the following command:
```sh
# The command below will prompt for input to indicate which one of 3 flip classifiers to download
moseq2-extract download-flip-file 
```

The following command shows how to download a pre-trained flip classifier
 and add automatically add its path to your existing `config.yaml` file.
```sh
# The command below will prompt for input to indicate which one of 3 flip classifiers to download
moseq2-extract download-flip-file --config-file config.yaml
```

Upon the command's completion, the flip classifier pickle (`.pkl`) file will be saved to your current working directory. 

#### Train Your Own Flip Classifier  
If your dataset does not work with our pre-trained flip classifiers, we provide a flip-classifier training
 [notebook](https://github.com/dattalab/moseq2-app/blob/dev/notebooks/Flip%20Classifier%20Training%20Notebook.ipynb). After using this notebook, add the absolute path of your custom classifier
  to the `flip_classifier` field `config.yaml` file.

### Step 3: Extract Data

To extract data, simply point `moseq2-extract` to any `depth.dat` file and 
 supply the config-file path using the `--config-file` flag in order to extract the recording 
 with the (potentially) updated parameters and path to the flip classifier included in your existing `config.yaml`. 
```sh
moseq2-extract extract ~/my_awesome_data/depth.data --config-file config.yaml 
```

This automatically select an ROI and extract data to the `proc` folder where `depth.dat` is located.  
When the extraction is completely, the results are stored in `proc/results.h5`, 
and a movie of the extraction is stored in `proc/results.mp4`.  

When the extraction completes, your recording folder should look like this,

```bash
session_1/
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

If everything worked, you should see an extraction that looks (within reason) like this,

[[https://github.com/dattalab/moseq2-docs/blob/master/media/videos/good_recording.gif]]

### Step 4: Aggregate Results and Generate Index File: `moseq2-index.yaml`
Once all of your raw data recordings have been extracted and are good quality, we must consolidate all of
 the output files in a single folder: `aggregate_results/`, in order to simplify keeping track of the training data.
 
Additionally, an Index File: `moseq2-index.yaml`, is generated upon creating the `aggregate_results/` folder.
 The `moseq2-index.yaml` is used to hold the metadata and unique identifiers (`uuid`) for
 all the extracted sessions included in `aggregate_results/` folder.

To aggregate your extraction results and generate the corresponding Index File, run the following command:
```sh
moseq2-extract aggregate-results
```

The above command will recursively search the current working directory for fully extracted recordings, copy the
 files contained within their respective `proc/` directories into a new folder `aggregate_results` under a new name. 
 Finally, it will generate the `moseq2-index.yaml` file in the current working directory, which contains all the c. 

The copied files in the `aggregate_results/` will be named according to the variables in the recording's
 `metadata.json` file with the following naming scheme: `{start_time}_{session_name}_{subject_name}`.

### Step 5: Specify Index File Groups
Here, the metadata for each session, stored in `metadata.json`, comes in handy,
 since this is loaded into the `metadata` field for each file, which is now assigned a unique key
 (so if you move your data around we can keep track of it).  Say you have recorded two sessions from two mice,
  each from a separate treatment group, which we'll call `group1` and `group2`.
  
You can use `moseq2-viz add-group` to specify groups in the index.

Below, the command below uses a flag `-k SubjectName` specifying the session metadata variable to search for in the index file, 
 then the `-v "mouse1"` flag is indicating which individual recordings' group we are updating.
 `moseq2-viz` will search all of the sessions, and any sessions where the `SubjectName` is "mouse1" will be assigned to group1.
 If you made a mistake and you want to change the metadata for a particular session, you can modify the yaml file manually.
 
```bash
moseq2-viz add-group -k SubjectName -v "mouse1" -g group1 moseq2-index.yaml
```

If you have a list of values you want to add to a group, use the following syntax,

```bash
moseq2-viz add-group -k SubjectName -v "mouse3" -v "mouse4" -v "mouse8" -v "mouse100" -g "groupd" moseq2-index.yaml
```

### Extracting data (batch)

For batch extractions, you will need [moseq2-batch](https://github.com/dattalab/moseq2-batch) installed.  
First, you need to generate a configuration file and download a flip classifier 
to use as the basis for the batch job as specified in [Steps 1&2](#Step-1:-Generate-a-Configuration-File:-config.yaml).

Next, run the following command to format the commands for a Slurm cluster, and pipe them to a file for executing later, `batch_command.sh`.

```
moseq2-batch extract-batch -c config.yaml > batch_command.sh
chmod a+x batch_command.sh
./batch_command.sh
```

Or to serially extract all of your data via the CLI:
```
moseq2-extract batch-extract [OPTIONS] INPUT_FOLDER
# To view the full list of available options, run:
moseq2-extract batch-extract --help
```

This ensures the file has the appropriate permissions and then executes the file as a command.  Slurm should report that jobs have been submitted.

# PCA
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

### Changepoint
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


# ARHMM Modeling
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

### Step 1: Get Best Fit Model

This command will save a plot `model_pca_changepoints.png/pdf` showing the comparative changepoint distribution curves
 between the trained model and the PCA scores. 
 
If there are multiple models in the inputted folder, 
 then the outputted figure will show multiple __dashed__ distribution curves representing distributions of unselected models,
 and 2 __solid__ distribution curves: 1 for the "Best"/chosen model with respect to the PCA-Changepoint durations,
 and 1 for the PCA-based Changepoint Distribution.
  
```bash
moseq2-viz get-best-model model_dir/ _pca/changepoints.h5 model_pca_changepoints
```

# Additional Resources
**moseq2-extract** [[Repository](https://github.com/dattalab/moseq2-extract)][[Documentation](https://github.com/dattalab/moseq2-extract/blob/release/Documentation.pdf)]

**moseq2-pca** [[Repository](https://github.com/dattalab/moseq2-pca)][[Documentation](https://github.com/dattalab/moseq2-pca/blob/release/Documentation.pdf)]

**moseq2-model** [[Repository](https://github.com/dattalab/moseq2-model)][[Documentation](https://github.com/dattalab/moseq2-model/blob/release/Documentation.pdf)]

**moseq2-viz** [[Repository](https://github.com/dattalab/moseq2-viz)][[Documentation](https://github.com/dattalab/moseq2-viz/blob/release/Documentation.pdf)]