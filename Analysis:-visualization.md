## Jupyter Notebook Instructions

View the [Interactive Model Results Notebook](https://github.com/dattalab/moseq2-app/blob/release/Model-Results-Extension.ipynb) for a full suite of interactive model results visualization and exploration tools.

## CLI Instructions

__Note: if you are modeling more than one experimental group, 
 ensure that you have already set the groups in the `moseq2-index.yaml` 
 file prior to creating any visualizations.__
 
To view additional configuration parameters for any of the commands listed below,
 use the `--help` flag after the `moseq2-viz` command name. E.g:
```bash
moseq2-viz plot-stats --help # "plot-stats" can be replaced with any command listed below
``` 

Let's say your directory now looks like this,
```bash
.
├── moseq2-index.yaml
├── aggregate_results/
├── _pca/
├── model_dir/
│   └── model.p
├── session_20180503101758
...
└── session_20180503112433
```

`moseq2-viz` contains all the functionality in order to produce visualizations from the
 extraction and modeling results.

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

### Step 2: Generate Syllable Crowd Movies

```bash
# generates crowd movies for the top 40 syllables with a maximum of 20 different examples of the syllable
moseq2-viz make-crowd-movies moseq2-index.yaml my_model.p --max-syllable 40 --max-examples 20
```

```bash
# generates 1 crowd movie of syllable "1" 
moseq2-viz make-crowd-movies moseq2-index.yaml my_model.p --specific-syllable 1 
```

```bash
# generates N crowd movies of syllable "1" with examples from sessions within a given group. For N = number of groups.
moseq2-viz make-crowd-movies moseq2-index.yaml my_model.p -separate-by groups --specific-syllable 1
```

```bash
# generates N crowd movies of syllable "1" with examples from specified sessions. For N = number of given session names.
moseq2-viz make-crowd-movies moseq2-index.yaml my_model.p -separate-by sessions -s session1 -s session2 --specific-syllable 1
```


Next we can visualize what we call `scalars` such as velocity and average measured height, length, etc.:  

```bash
moseq2-viz add-group -k SubjectName -v "mouse1" -g group1 moseq2-index.yaml
```

MoSeq2-viz will search all of the sessions, and any sessions where the SubjectName is "mouse1" will be assigned to group1.  If you made a mistake and you want to change the metadata for a particular session, you can modify the yaml file directory.

```bash
moseq2-viz add-group -k SubjectName -v "mouse2" -g group2 moseq2-index.yaml
```

If you have a list of values you want to add to a group, use the following syntax,

```bash
moseq2-viz add-group -k SubjectName -v "mouse3" -v "mouse4" -v "mouse8" -v "mouse100" -g "groupd" moseq2-index.yaml
```

With the groups specified we can visualize things a few different ways. First, we can plot the syllable usages for each group (average and bootstrap confidence interval shown on a per session basis, i.e. one sample is one session),

```bash
moseq2-viz plot-stats moseq2-index.yaml my_model.p --group group1 --group group2
```

To plot the average velocity of the rodent for each syllable,

```bash
moseq2-viz plot-stats moseq2-index.yaml my_model.p --stat velocity_2d_mm --group group1 --group group2
```

Next we can visualize what we call `scalars` such as velocity and average height,

```bash
moseq2-viz plot-scalar-summary moseq2-index.yaml
```

To visualize the average position density heatmaps per group,

```bash
moseq2-viz plot-group-position-heatmaps moseq2-index.yaml
```

To visualize the position density heatmaps per sessions,

```bash
moseq2-viz plot-verbose-position-heatmaps moseq2-index.yaml
```

You don't need to specify groups or a model here, by default each group is shown separately. Finally, we can visualize the transition graphs and their differences,

```bash
moseq2-viz plot-transition-graph moseq2-index.yaml my_model.p --group group1 --group group2
```

Beyond that, we have included convenience functions for packing the data into dataframes for custom plotting and analysis.  See the [notebook linked here](https://github.com/dattalab/moseq2-app/blob/release/Model-Results-Extension.ipynb).

