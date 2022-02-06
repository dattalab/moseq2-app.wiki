# Overview
<!-- This wiki page contains... -->
MoSeq2 Analysis Visualization Notebook consists of interactive tools to analyze MoSeq model results.
This notebook provides the following tools for analyzing behavior with MoSeq:
- computing syllable statistics
- interactive syllable labeling
- interactive syllable statistics graphs
- syllable transition analysis

This notebook doesn't have to be run linearly, but you must ALWAYS run the `Load Progress` section before running interactive tools in the notebook.

# Project Setup
If you are using Conda, and the environment name is `moseq2-app`, please run `conda activate moseq2-app` to activate the environment. If you are using the Docker container, please make sure your MoSeq container is running. 

To run this notebook, you need the following files in your data directory:
- `progress.yaml` (the `progress.yaml` file that contains all the required MoSeq paths)
- `model.p` (trained ARHMM to compute statistics from)
- `moseq2-index.yaml` (the `moseq2-index.yaml` generated containing paths to extracted sessions that will be used to generate syllable crowd movies)
- `config.yaml` (configuration file that contains configured parameters throughout the MoSeq pipeline)
- `_pca/` (PCA-related data generated from the PCA section)
- `aggregate_results/` (aggregated session data)

To better organize the extraction, modeling, and analysis results, you can copy the MoSeq notebooks to the base directory and navigate to the base directory using `cd`.

At this stage, the base directory should contain the necessary files above, as shown below:
```
.                   ** current working directory
└── <base_dir>/
    ├── progress.yaml
    ├── config.yaml
    ├── moseq2-index.yaml
    ├── model_session_path/
    ├   └── model.p
    ...
    ├── _pca/
    └── aggregate_results/

```
To run the notebooks, in Terminal, navigate to the directory with the notebooks, run `jupyter notebook` to start the Jupyter server. You can read more about how to run code in Juypter Notebooks in [the official documentation](https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Running%20Code.html).

**Note: this notebook uses `progress.yaml` to keep track of all the necessary paths.** Please ensure you run the `Load Progress` cell before running any analysis modules. If the PCA and modeling steps are done uing the Command Line Interface, set `init = True` and `overwrite = True` in `progress_paths = restore_progress_vars(progress_file=progress_filepath, init = False, overwrite = False)`.

# Compute Syllable Statistics
Compute Syllable Statistics section produce 2 dataframes: `scalar_df` and `mean_df`. The two dataframes are used to generate the behavioral summary, which we call the fingerprint.

## `scalar_df`
`scalar_df` is a vertically stacked dataframe of scalar values measured during the extraction step, aligned with the model_labels and timestamps. The shape would be (sum_of_session_frames, 31). To view all the measured scalars, type `print(scalar_df.columns)`
This dataframe can be used to plot the scalar feature values for any session over time. The cell output in the notebook shows a preview of the top 5 rows in the dataframe, with `scalar_df.head()`.

**Notes:** The units for `area_mm`,`area_px` are square mm and square px respectively. For `velocity_2d_mm`, `velocity_2d_px`, `velocity_3d_mm` and `velocity_3d_px`, the values represent the difference between consecutive frames. Therefore, to attain velocity, the values in the dataframe need to multiply by the frame rate (eg. 30fps). 

This dataframe contains the following columns:
| column name          | description                                                                  | unit        |
|----------------------|------------------------------------------------------------------------------|-------------|
| angle                | mouse head original orientation                                              | rad         |
| area_mm              | the area of the mouse                                                        | mm^2        |
| area_px              | the area of the mouse                                                        | pixel       |
| centroid_x_mm        | mouse centroid x coordinate                                                  | mm          |
| centroid_x_px        | mouse centroid x coordinate                                                  | pixel       |
| centroid_y_mm        | mouse centroid y coordinate                                                  | mm          |
| centroid_y_px        | mouse centroid y coordinate                                                  | pixel       |
| height_ave_mm        | average height across the whole mouse                                        | mm          |
| length_mm            | mouse length                                                                 | mm          |
| length_px            | mouse length                                                                 | pixel       |
| velocity_2d_mm       | mouse 2D velocity                                                            | mm/frame    |
| velocity_2d_px       | mouse 2D velocity                                                            | pixel/frame |
| velocity_3d_mm       | mouse 3D velocity                                                            | mm/frame    |
| velocity_3d_px       | mouse 3D velocity                                                            | pixel/frame |
| velocity_theta       | mouse angular velocity                                                       | rad/frame   |
| width_mm             | mouse width                                                                  | mm          |
| width_px             | mouse width                                                                  | pixel       |
| dist_to_center_px    | distance between mouse center and arena center                               | pixel       |
| group                | the assigned experimental group                                              | NA          |
| uuid                 | session uuid                                                                 | NA          |
| h5_path              | extraction h5 file path                                                      | NA          |
| timestamps           | frame timestamp                                                              | ms          |
| frame index          | index of the frame in the recording                                          | NA          |
| SessionName          | name of the session in metadata                                              | NA          |
| SubjectName          | name of the subject in metadata                                              | NA          |
| StartTime            | session recording start time                                                 | NA          |
| labels (original)    | unsorted syallable label                                                     | NA          |
| labels (usage sort)  | syllable label sorted by usage                                               | NA          |
| labels (frames sort) | syllable label sorted by frames                                              | NA          |
| onset                | boolean for whether this frame is the start of the syllable (syllable onset) | NA          |
| syllable index       | syllable index                                                               | NA          |

## `mean_df`
`mean_df` is a dataframe of the average syllable-scalar values for all the features included in `scalar_df` grouped by the resorted syllable labels, model groups, and UUIDs. This dataframe will be used to plot mean syllable statistics and perform hypothesis testing. The cell output in the notebook shows a preview of the top 5 rows in the dataframe, with `mean_df.head()`.

**Notes:** In `compute_behavioral_statistics` function, `count` parameter can be either `'usage'` or `'frames'`. `'usage'` indicates that the syllables are computed by run-length encoding (RLE) and`'frames'` means syllables are counted by the number of frames.
 For example, for `00000 11110 11111`, when `count = 'usage'`, syllable 0 will be 0.5 and syllable 1 will be 0.5 because RLE for the sequence would be `0101`. When `count = 'frames'`, syllable 0 will be 0.4 and syllable 1 will be 0.6. 

## Generate Behavioral Summary (Fingerprints)
Fingerprints summarize behavior by showing distributions of MoSeq scalar values and MoSeq syllables. The plots are generated using `scalar_df` and `mean_df` above. The `n_bins` variables control the number of bins to bin the scalar values and the MoSeq column shows the values by syllables.

If there is no `sklearn.preprocessing` object passed into the function, the unscaled raw percentage usages within each bin and each MoSeq syllable will be plotted, as shown below.
![Fingerprint no preprocessor](https://github.com/dattalab/moseq2-app/blob/release/media/fingerprint_noscale.png)

If an `sklearn.preprocessing` object such as `MinMaxScaler()`, the data will be scaled within a session, as shown below.
![fingerprint scaled minmax](https://github.com/dattalab/moseq2-app/blob/release/media/fingerprint_scaled_minmax.png)

## Linear Classifiers 
MoSeq syllables and MoSeq kinematic scalar values can be used to train linear classifiers to predict experimental groups. The linear classifier uses data from the summary dataframe in the fingerprint plot. If `n_bins` is set to `None`, the number of bins for the scalars matches the number of syllables, so that the scalar linear classifier and the MoSeq syllable classifier have compatible feature lengths. The `classifier_fingerprint` outputs a dictionary that stores the results from the linear classifier. 

`y_true` and `y_pred` are the true labels and the predicted labels in the test data in cross-validation. `coefs` is the coefficients of the features in the linear classifier. `accuracy` keeps track of the prediction accuracy in test data. To better compare the results, we also train the classifier on shuffled data. `shuff_y_true` and `shuff_y_pred` are the true labels and the predicted labels in the test data in the shuffled data. `shuff_coefs` is the coefficients of the features in the linear classifier trained on shuffled data. `shuff_accuracy` keeps track of the prediction accuracy in test data for the shuffled data. You can use methods of your choice to further analyze the data and compare it with the shuffled data.

The normalized confusion matrices and the model coefficients can be visualized as below. From the coefficient plot, you can see how the features contribute to the linear classifier.

![syllable confusion matrix](https://github.com/dattalab/moseq2-app/blob/release/media/syll_classifer.png)
![coefficient](https://github.com/dattalab/moseq2-app/blob/release/media/coeff.png)

# Interactive Syllable Labelling
Interactive Syllable Labelling is for assigning behavioral labels and short descriptions to syllables by observing the crowd movies and the Syllable Info table. This widget will automatically generate crowd movies and store them in a folder called `crowd_movies` in the model-specific subfolder, specified in `model_session_path` in the progress.yaml file. A `syll_info.yaml` will be generated in the model-specific subfolder to record the syllable names and short descriptions.

![Interactive Syllable Labeller](https://github.com/dattalab/moseq2-app/blob/release/media/photoisl.png)
### Instructions
- Run the cell to launch the interactive Syllable Labelling Tool.
- Select a syllable from the `Syllable` dropdown menu to view the associated crowd movie and syllable info.
- Use the `Playback Speed` slider to adjust the crowd movie playback speed to better observe the behavior associated with short/fast syllables.
- Enter the syllable label in the `Syllable Name` field and desired description in `Short Description`.
- Click `Save Setting` to save the syllable label and description for later analysis.
- Use `Next` and `Previous` to navigate between syllables and the syllable label and description will be automatically saved when using these buttons.

# Interactive Syllable Statistics Graphing
Interactive Syllable Statistics Graphing is for plotting different syllable statistics and their differences in the modeled groups. The dendrogram displayed below the statistics plot represents the hierarchically sorted pairwise distances between the given model's autoregressive matrices representing the syllables.
![Interactive Stats Graphing](https://github.com/dattalab/moseq2-app/blob/release/media/istat.png)

### Instructions
- Run the cell to launch the Interactive Syllable Statistics Tool.
- Select the parameters from the dropdown menus to control the graph. 
    - If you select `Difference` from the `Sorting` dropdown menu, the syllables will be sorted by the value difference between two groups and additional menus will appear for statistical testing to test whether the differences between groups are significant.  
    - If you select `group` from `Grouping`, the mean of all the sessions within each group will be plotted in the graph.
    - If you select `SessionName` or `SubjectName`, you can select multiple sessions/subjects in the `Sessions` menu by holding down the [Ctrl]/[Command]/[Shift] key. you can click on the legend items to selectively hide the corresponding data points.
    - If you have labeled the syllables, you can use specify the syllables you want to plot in the `Syllable to Display` field, such as "run", "walk" etc. The text input is not case-sensitive.
- Select a threshold criterion from the "Threshold By" dropdown menu. Use the Thresholding Slider to include syllables with statistics within a specific value range.
- Hover over the circle data points to display a pop-up window with additional syllable metadata.

# Syllable Transition Analysis
Interactive Syllable Transition Graph Tool is for exploring the behavioral transition space of your modeled groups. Find sequences of behavior,e.g. bigrams/trigrams, at different usage/transition probability ranges, and gain a better understanding of the differences across your modeling groups.

![Interactive Transition](https://github.com/dattalab/moseq2-app/blob/release/media/itrans.png)
### Instructions
- Run the cell to launch the Interactive Syllable Transition Graphing Tool.
- Use `Graph Layout` DropDown Menu to specify the graph layout and `Node Coloring` to specify the scalar value the node colors are based on.
- Use the `Threshold Edge Weights` slider to select a range for syllable transition probabilities to display in the graphs.
- Use the `Threshold Nodes by Usage` slider to select a range for syllable usages to display in the graphs.
- Use the `Threshold Nodes by speed to select a range for syllable speed to display in the graphs. The slider below Node Coloring changes with the Node Coloring selection. 

**Note: Nodes outside the threshold will be hidden.**
