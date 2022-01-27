# Overview
<!-- overview of how moseq stores data, how it looks for data, and how users should copy jupyter notebooks to experiment folder -->

## Project setup and directory structures

### Currently Supported Depth File Extensions
The currently accepted depth data extensions are:
- `.dat` (raw depth files from our kinect2 data acquisition software)
- `.tar.gz` (compressed depth files from our kinect2 data acquisition software)
- `.avi` (compressed depth files from the `moseq2-extract` CLI)
- `.mkv` (generated from Microsoft's recording software for the Azure Kinect)

**We recommend recording more than 10 hours of depth video (~1 million frames at 30 frames per second) to ensure quality MoSeq models**

### Directory Structures
Each MoSeq project is contained within a base directory. 

To better organize the extraction, modeling, and analysis results, you can copy the MoSeq notebooks to the base directory and navigate to the base directory using `cd` when you are using the notebooks. 

You should see the base directory using  `ls` in your current working directory and `cd` to change the directory when you use the CLI. To better organize the output, you may want to specify `<base_dir>` as your input directory and output directory in the CLI commands, if your working directory is not `<base_dir>`. 

At this stage, the base directory should contain **separate subfolders** for each depth recording session. The directory stucture is as shown below:

```
.                   ** current working directory
└── <base_dir>/     ** base directory with all depth recordings
    ├── session_1/  ** - the folder containing all of a single session's data
    ├   ├── depth.dat        ** depth data - the recording itself
    ├   ├── depth_ts.txt     ** timestamps - csv/txt file of the frame timestamps (2 columns, recording timestamps in ms and nidaq timestamps)
    ├   └── metadata.json    ** metadata - json file that contains the rodent's info (group, subjectName, etc.)
    ...
    ├── session_n/
    ├   ├── depth.dat
    ├   ├── depth_ts.txt
    └── └── metadata.json

```

__Note: if your data was acquired using an Azure Kinect, you will not have `depth_ts.txt` or `metadata.json` in your session subfolders. MoSeq will automatically generate the necessary files.__ The directory structure would be the following:
```
.                   ** current working directory
└── <base_dir>/
    ├── session_1/ ** - the folder containing all of a single session's data
    ├   └── session_1.mkv    ** depth data - the recording itself
    ...
    ├── session_n/ **
    └── └── session_n.mkv
    
```
### After generating `progress.yaml`, `config.yaml`, and downloading the `Flip Classifier File`

Running the MoSeq2 Extract Modeling Notebook on your data the first time, the Notebook will generate necessary yaml files in the analysis pipeline. You can find more information in the [yaml Files in MoSeq Pipeline section](https://github.com/dattalab/moseq2-app/wiki/Directory-Structures-and-yaml-Files-in-MoSeq-Pipeline#yaml-files-in-moseq-pipeline).
```
.                   ** current working directory
└── <base_dir>/
    ├── config.yaml
    ├── progress.yaml
    ├── flip_classifier_k2_c57_10to13weeks.pkl
    ├── session_1/ 
    ├   ├── depth.dat        
    ├   ├── depth_ts.txt     
    ├   └── metadata.json    
    ...
    ├── session_n/ 
    ├   ├── depth.dat
    ├   ├── depth_ts.txt
    └── └── metadata.json
```
### After running Interactive ROI Detection Tool
**Running Interactive ROI Detection Tool in MoSeq2 Extract Modeling Notebook is an optional step**. After running the Interactive ROI Detection Tool, the notebook generates a `session_config.yaml` that is later used in the extraction step.

```
.                   ** current working directory
└── <base_dir>/
    ├── config.yaml
    ├── session_config.yaml
    ├── progress.yaml
    ├── flip_classifier_k2_c57_10to13weeks.pkl
    ├── session_1/ 
    ├   ├── depth.dat
    ├   ├── depth_ts.txt
    ├   └── metadata.json
    ...
    ├── session_n/ 
    ├   ├── depth.dat
    ├   ├── depth_ts.txt
    └── └── metadata.json
```

### After extracting the data
```
.                   ** current working directory
└── <base_dir>/.
    ├── config.yaml
    ├── session_config.yaml
    ├── progress.yaml
    ├── flip_classifier_k2_c57_10to13weeks.pkl
    ├── session_1/
    ├   ...
    ├   └── proc/
    ├   ├   ├── roi.tiff
    ├   ├   ├── first_frame.tiff
    ├   ├   ├── bground.tiff    
    ├   ├   ├── results_00.yaml   ** .yaml file storing extraction parameters
    ├   ├   ├── results_00.h5     ** .h5 file storing extraction
    ├   └   └── results_00.mp4    ** extracted video
    └── session_n/
    ├   ...
    ├   └── proc/
    ├   ├   ├── roi.tiff
    ├   ├   ...
    ├   ├   ├── results_00.yaml
    ├   ├   ├── results_00.h5
    └   └   └── results_00.mp4
        
```

### After aggregating the extraction results
The following cell will search for the `proc/` subfolders containing the extraction output, and copy them to a single `aggregate_results/` folder. An index file called `moseq2-index.yaml` will also be generated with metadata for all extracted sessions. 

The `aggregate_results/` folder contains all the data you need to run the rest of the pipeline. The PCA and modeling step will use data in this folder.
```
.                   ** current working directory
└── <base_dir>/.
    ├── aggregate_results/ **
    ├   ├── session_1_results_00.h5   ** session 1 compressed extraction + metadata 
    ├   ├── session_1_results_00.yaml ** session 1 extraction parameters
    ├   ├── session_1_results_00.mp4  ** session 1 extracted video
    ...
    ├   ├── session_n_results_00.h5   ** session n compressed extraction + metadata 
    ├   ├── session_n_results_00.yaml ** session n extraction parameters
    ├   └── session_n_results_00.mp4  ** session n extracted video
    ├── config.yaml
    ├── moseq2-index.yaml ** # index file
    ├── session_1/
    ...
    └── session_n/
```
### After running PCA steps
Results from the PCA step will be stored in the newly generated directory  `_pca`.
```
.                   ** current working directory
└── <base_dir>/.
    ├── _pca/
    ├   ├── pca.h5      ** pca model compressed file
    ├   ├── pca.yaml    ** pca model YAML metadata file
    ├   ├── pca_components.png
    ├   └── pca_scree.png
    ├── aggregate_results/
    ├── config.yaml
    ├── moseq2-index.yaml
    ├── session_1/
    ...
    └── session_n/

```
### After computing model-free changepoints
**Computing model-free changepoints is an optional step** if you don't plan to use it as a reference to find the model that best matches the changepoints. After computing model-free changepoints, `changepoints_dist.png` will be added to `_pca`.
```
.                   ** current working directory
└── <base_dir>/.
    ├── _pca/ 
    ├   ├── pca.h5
    ├   ├── pca_scores.h5
    ├   ...
    ├   ├── changepoints.h5  ** HDF5 file that contains the computed changepoints for each session used to produce the block duration distribution plot.
    ├   └── changepoints_dist.pdf/png ** Images that contain the distribution of behavior block durations captured by the PCs.
    ├── aggregate_results/ 
    ├── config.yaml
    ├── moseq2-index.yaml
    ├── session_1/
    ...
    └── session_n/
```

### After training the ARHMM model(s)
Trained model(s) will be stored in the newly generated directory, specified in `base_model_path`.

After training 1 model, `model.p`, the directory structure will be as shown below.
```
.                   ** current working directory
└── <base_dir>/.
    ├── _pca/ 
    ├── aggregate_results/ 
    ├── <base_model_path>/
    ├   └── model.p
    ├── moseq2-index.yaml/
    ├── config.yaml
    ├── session_1/
    ...
    └── session_n/
```

After training multiple model, (eg. 3 models, `model1.p`, `model2.p` and `model3.p`), the directory structure will be as shown below.
```
.                   ** current working directory
└── <base_dir>/.
    ├── _pca/ 
    ├── aggregate_results/ 
    ├── <base_model_path>/
    ├   ├── model1.p
    ├   ├── model2.p
    ├   └── model3.p
    ├── moseq2-index.yaml/
    ├── config.yaml
    ├── session_1/
    ...
    └── session_n/
```
The Setup Directory Structure for Analyzing Model(s) cell in MoSeq2-Analysis-Visualization-Notebook detects all the models and creates a model-specific folder for each model and copies the model to the respective folder. For example, if there are three models in `base_model_path` (eg. `model1.p`, `model2.p` and `model3.p`), the directory structure will be as shown below.
```
.                   ** current working directory
└── <base_dir>/.
    ├── _pca/ 
    ├── aggregate_results/ 
    ├── <base_model_path>/
    ├   ├── model1.p
    ├   ├── model2.p
    ├   └── model3.p
    ├   ├── model1/
    ├   ├   └── model1.p
    ├   ├── model2/
    ├   ├   └── model2.p
    ├   └── model3/
    ├   ├   └── model3.p
    ├── moseq2-index.yaml/
    ├── config.yaml
    ├── session_1/
    ...
    └── session_n/
```

### After running syllable labeller
After running syllable labeller tool, syllable crowd movies based on the model of interest will be generated in the respective folder. For example, if there are three models in `base_model_path` (eg. `model1.p`, `model2.p` and `model3.p`), and `model1.p` is the one in the model of interest.
```
.                   ** current working directory
└── <base_dir>/.
    ├── _pca/ 
    ├── aggregate_results/ 
    ├── <base_model_path>/
    ├   ├── model1.p
    ├   ├── model2.p
    ├   └── model3.p
    ├   ├── model1/
    ├   ├   ├── model1.p
    ├   ├   └crowd_movies
    ├   ├   ├    ├syll1.mp4
    ├   ├   ├    ...
    ├   ├   ├    └sylln.mp4
    ├   ├── model2/
    ├   ├   └── model2.p
    ├   └── model3/
    ├   ├   └── model3.p
    ...
```

## yaml Files in MoSeq Pipeline
###  `progress.yaml` File

This notebook generates a `progress.yaml` file that stores the file paths to data generated from this notebook, including extraction data files, PC scores of the extractions, and model results.

If your notebook kernel is shut down, you can load the progress file to 'restore' your progress. The progress file may **not** correctly track MoSeq pipeline operations that were executed outside this notebook (for example, if you were to run PCA using the command line interface). If necessary, you can manually modify the paths in the progress file or the corresponding `progress_paths` dictionary to access the output of these external operations.

We recommend running the notebooks from the folder where your data is located so the results are better organized. In that case, you can specify the `base_dir` as `./` (or the current folder). 

If you run the MoSeq2 Extract Modeling Notebook to initialize or restore a `progress.yaml` file, `progress.yaml` file will be generated if there is not such a file in the base directory. When generating the `progress.yaml` file, the program will scan through the folder that stores all the depth recordings, the base directory, and determine the progress of the analysis pipeline. Otherwise, the program will try to find the `progress.yaml` file or the last saved checkpoint to determine the progress of the analysis pipeline.



- If there is a `progress.yaml` file in the directory, the information will be loaded into the progress_paths dictionary. The `check_progress` function will print progress bars for each pipeline step in the notebook. The extraction progress bar indicates the total number of extracted sessions detected in the provided `base_dir` path.
- It prints the session names that haven't been extracted. __Note: the progress does not reflect the contents of the aggregate_results/ folder.__
- The remainder of the progress bars are derived from reading the paths in the `progress_paths` dictionary, and the bars will fill up if the included paths are found.


###  `config.yaml` File
The notebook generates a `config.yaml` that holds all configurable parameters for all steps in the MoSeq pipeline, such as extraction parameters and PCA parameters. The file is initialized with default values we empirically found to work best for C57BL/6. <!---I don't know if this part is correct-->

Parameters will be added to this file as you progress through the notebook. The config file can be used to run an identical pipeline in future analyses. 

###  `session-config.yaml` File
The notebook generates a `session-config.yaml` that holds all configurable extraction parameters for each session. During initialization, the depth of the bucket in each session gets detected and the values are stored in `session-config.yaml`. If you use the Interactive ROI Detection Tool to configure parameters for specific sessions, the new parameters are stored in`session-config.yaml`. 

### `moseq2-index.yaml` File
During the aggregating results step, the `proc/` subfolders generated by extraction are copied to a single `aggregate_results/` folder. The notebook generates a `moseq2-index.yaml` from the metadata for all extracted sessions. The `aggregate_results/` folder contains all the data you need to run the rest of the pipeline. The PCA and modeling step will use data in this folder.

**Important Note: The index file contains UUIDs to map each session to a specific extraction. If you want to re-extract session(s), delete the existing `moseq2-index.yaml` file and re-aggregate the extracted results to keep the `moseq2-index.yaml` updated.** Not doing so may cause `KeyError`s in the PCA and modeling steps.



