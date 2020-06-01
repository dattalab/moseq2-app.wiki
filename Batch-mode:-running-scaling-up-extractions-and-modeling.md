# Batch mode

Using the library `moseq2-batch`, you can scale up the extraction and modeling process with ease.

## Running a parameter scan

To run a parameter scan, use the `learn-model-parameter-scan` CLI function built into `moseq2-batch`. It accepts a file path to a `SCAN_FILE`. The scan file contains parameter definitions to perform gridsearches across ARHMM model hyperparameters, such as `kappa`, `gamma`, or `alpha`. Generally, we have found that changing `kappa` has the biggest effect of model outcome, so we normally focus our searches on `kappa`.

You can aggregate the results from this batch of models using `moseq2-batch aggregate-modeling-results -d out.h5` to save the results in an h5 file named `out.h5`. It contains the following keys:

| name  |  description |
|---|---|
| labels  | Behavior labels for each model and animal  |
| metadata | information used in the model, i.e. hyperparameters |
| scans | what values each scanned parameter had for each model |
| filenames | the model file names from each scan |
