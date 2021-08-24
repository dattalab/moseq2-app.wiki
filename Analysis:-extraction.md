An example of a bad quality recording can be found [here](https://storage.googleapis.com/moseq2-examples/bad-session.tar.gz) and a good quality recording [here](https://storage.googleapis.com/moseq2-examples/good-session.tar.gz).

Let's say you have a folder of raw data (unzip it if you made a tarball during acquisition),

```bash
.
├── depth.dat
├── depth_ts.txt
├── metadata.json
├── proc
├── rgb.mp4
└── rgb_ts.txt
```

## Jupyter Overview

### ROI Detection GUI

The Interactive ROI Detection Tool can be used to find the appropriate parameters to correctly extract your entire dataset. The tool will automatically detect the appropriate depths to capture, detect the ROI, and test the flip classifier on a cropped frame, giving a workable baseline to fine-tune certain filtering or height parameters.  
<!---
This tool can be useful to diagnose certain extraction anomalies, properly remove any noise or wall reflections, indicate min and max rodent heights to capture, filtering out tails or cables, etc. 

Use this interactive tool to optimize the extraction parameters before extracting all of your data. Most of the parameters are related to detecting the Region of Interest (ROI), which is the region occupied by the mouse. This tool can also be used to catch possibly corrupted or inconsistent sessions, and to diagnose ROI detection/extraction errors.

### Usage
- Run the following cell launch the ROI Detection Tool.
- Click on a session from `Session Select` to load the session for interactive ROI detection.
- Drag the slider or change the number on the right of the slider to change the parameters. Click away from the slider such that the handle change from blue to white to set the parameters.
- Use the `Current Frame` slider to change the displayed preview session frame in the bottom 2 plots.
- Use the `Frame Range to Extract` slider to select the range of frames to include in the preview video segment. Click `Extract Example` to extract the selected frames and display the preview video.
- **If the parameters for the session's ROI are acceptable, the dot next to the session name will turn green, indicating that the session is ready for extraction**. If the parameters for ROI haven't been examined or aren't acceptable, the dot next to the session name will be red.
- Click `Save ROI` if you want to save the current parameters and mark the session as passing, ignoring the warning.
- Click `Check All Sessions` to check if the parameters for all the sessions are acceptable. If you have set parameters for specific sessions, those parameters will be check. Otherwise, the default and autodetect parameters will be checked. A set of filters described [here](https://github.com/dattalab/moseq2-app/wiki/Analysis:-extraction#check-all-session-protocol) will be applied to detect possible poor extractions.
- Click `Save Parameters` to save the parameters for extraction when all sessions pass.

### Troubleshooting for Not Passing Sessions
#### ROI Not Detected Correctly
Adjust the Depth Range Selector to include the depth range of the detected bucket floor distance (which can be found by hovering over the Background image with your mouse). You can also manually enter slider values by clicking on the numbers.
If the mouse seems to be cropped when at the bucket edge, increase the "dilate iterations" settings to enlarge the size of the included floor area.
#### Too Much Noise Around Mouse Body
Use the Rodent Height Threshold Slider to remove any noise/speckle from the bucket floor or walls. 
Ensure the min height parameter is small enough to only filter out floor reflections. Do not exclude too much of the mouse's body.
Ensure the max height parameter is large enough to include the largest possible mouse height, (i.e., when the mouse is rearing). A reasonable value is around 100 mm for Kinect v2 recordings.
Hover over the mouse in either of the bottom two plots to explore its height.
#### Flagged Session
If a session is flagged, click on the session and adjust the parameters until the session passes. Click `Save Parameters` to save the parameters. The `Save ROI` button can be used to manually accept a session's parameter set.

__Note: if the cell seems to be running out of memory after the first use, set `compute_all_bgs=False` to reduce the memory pressure.__

-->

## Check All Session Protocol

Upon running `Check All Sessions`, the following checks will occur:
 - The ROI for each session will be computed (if it wasn't already) using the set of configuration parameters. I.e. the current values of all the displayed widgets.
 - The number of pixels within each captured ROI will be counted and compared with the latest passing baseline ROI. (If no ROI is considered passing prior to running the command, all the sessions will be compared to the first one).
Note: If not all the sessions pass, you can navigate to the failing session(s) and fine tune their specific parameters to match the other cases. __Ensure to save the parameters after setting a different/unique parameter set to an individual session.__ This way the `session_config.yaml` will used to extract each session with its respective set parameters.

### Extract All Sessions

If the extraction looks satisfactory, you may proceed to next cell the extract all (or some) of your data using your configured parameters.

<img src="https://drive.google.com/uc?export=view&id=1u56FBUe9HCFhbNbV1IEkyu2af4H_-atq">

### Aggregate Results and Generate Index File

Finally, aggregate the results of all the extracted sessions into a single folder, and generate an index file containing metadata about all the extracted sessions.

<img src="https://drive.google.com/uc?export=view&id=1iK82OLabrzfAQihvG1JRaIoh_e9NuRcL">

## Extraction Validation Tests
<!---

__Error tests__: 
- Count Dropped Frames: an error is raised if a session is missing >5% of the frames based on timestamps (requires a timestamp file).
- Missing Mouse Check: raises an error if a mouse is missing from the video for any reason for >5% of the session's total frames.
- Scalar Anomaly: raises an error if >5% of a session's computed scalar values are NaN.

__Warning tests__:
- Size Anomaly: Warning is raised when a mouse's detected body size on a given frame is greater than 2 standard deviations from the mean size throughout the session.
- Scalar Anomaly: Warning is when scalar values such as velocity, height, etc. on a given frame are classified as outliers using the [EllipticEnvelope
](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.EllipticEnvelope.html) algorithm. 
- Position Anomaly: There are two cases that raise warnings:
    1. Mouse is stationary for >5% of the session.
    2. Mouse's position distribution is at least 2 standard deviations away from the mean of all the sessions, measured using Kullback–Leibler divergence. (This would occur, for example, if a mouse explored a much larger or smaller region of the arena compared to the other recordings in the dataset.)

-->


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

```
crop_size:
- 80
- 80
bg_roi_dilate:
- 10
- 10
bg_roi_shape: ellipse
bg_roi_index: 0
bg_roi_weights:
- 1
- 0.1
- 1
min_height: 10
max_height: 100
fps: 30
flip_classifier: /home/jm447/moseq2/flip_classifier_k2_largemicewithfiber.pkl
flip_classifier_smoothing: 51
use_tracking_model: true
tracking_model_ll_threshold: -100
tracking_model_mask_threshold: -16
tracking_model_ll_clip: -100
tracking_model_segment: true
cable_filter_iters: 0
cable_filter_shape: rectangle
cable_filter_size:
- 5
- 5
tail_filter_iters: 1
tail_filter_size:
- 9
- 9
tail_filter_shape: ellipse
spatial_filter_size:
- 3
temporal_filter_size:
- 0
chunk_size: 1000
chunk_overlap: 0
output_dir:
write_movie: true
use_plane_bground: false
config_file:
```
The copied files in the `aggregate_results/` will be named according to the variables in the recording's
 `metadata.json` file with the following naming scheme: `{start_time}_{session_name}_{subject_name}`.


### Extracting data (batch)

For batch extractions, you will need [moseq2-batch](https://github.com/dattalab/moseq2-batch) installed.  
First, you need to generate a configuration file and download a flip classifier 
to use as the basis for the batch job as specified in [Steps 1&2](#Step-1-Generate-a-Configuration-File).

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


## Train a New Flip Classifier

If your input data is not compatible with any of the currently available flip-classifiers, it is recommended that you train your own flip classifier using the following provided Jupyter Notebook.

The latest interactive Jupyter Notebook streamlining the flip classifier can be found [here]()

## Group Setter
<!--- 
The `group` field in the `moseq2-index.yaml` is used to store group labels, so the sessions can be grouped by experimental design for downstream analysis. Group labels in the `moseq2-index.yaml` can be used analyses comparing different cohorts or experimental conditions. Initially, all sessions are labeled "default" and the Group Setter tool below is used to assigning group labels to sessions. This step requires that all your sessions have a metadata.json file containing a session name.

Usage:
- Run the following cell to launch the Group Setter tool.
- Click on a column name to sort the table by values in the column.
- Click the filter button to filter the values in a column.
- Click on the session to select the session. To select multiple sessions, click the sessions while holding the CTRL/COMMAND key, or click the first and last entry while holding the SHIFT key.
- Enter the group name in the text field and click `Set Group` to update the `group` column for the selected sessions.
- Click the `Update Index File` button to save current group assignments.
-->

## Scalar Summary for Further Extraction Diagnostics
<!---
The following visualization tools could be used to discover sessions where the measured mouse sizes, speeds are possible outliers. If outlier sessions do exist, refer to the following diagnostic steps:
- Preview the extraction video using the [Preview Extractions tool](#Review-Extraction-Output-(optional)) and check for any irregularities that could indicate the session either need to be re-extracted or discarded (due to different forms of corruption).
- Run the [Position Heatmaps Cell](#Plot-Position-Heatmaps-For-Each-Session-(Optional)) to determine whether a session's ROI was correctly computed.
-->