## Test Datasets
We have 4 datasets for users to explore MoSeq's functionalities. In the datasets, the mice are injected with amphetamine in some sessions and saline in others. We want to use these datasets to show users how MoSeq is useful in distinguishing different behavioral patterns in different experimental groups.

## Getting started
There are two ways you can download the MoSeq test datasets: 1. through the download links 2. through the download bash scripts.

- **If you are interested in running the full MoSeq pipeline on a smaller dataset**, you can download the small dataset [here](https://moseq-data.s3.amazonaws.com/small_test_ds.zip) and you can find more information and the download script in [the small dataset section](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data#small-dataset).

- MoSeq extraction can take be time consuming so **if you want to try running the PCA and modeling steps**, you can find a fully extracted dataset [here](https://moseq-data.s3.amazonaws.com/full_extracted_test_ds.zip) and you can find more information and the download script in [the extracted full dataset section](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data#extracted-full-dataset).

- **If you are interested in running the Analysis and Visualization Notebook to see the output from an example model**, you can download the extracted data with model results dataset [here](https://moseq-data.s3.amazonaws.com/example_data_with_results.zip) and you can find more information and the download script in [the extracted full dataset with model results](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data#extracted-full-dataset-with-model-results).


**Note:** If you are on **WSL2/linux (Ubuntu/Debian)**, you might need to install the `unzip` package before you run the download scripts:
```bash
sudo apt install unzip
```

### Small Dataset
The small dataset contains 20 sessions of depth videos. In 10 sessions, the mice are injected with amphetamine and in the other 10 sessions, the mice are injected with saline.

You can download the small dataset using [this download script](https://github.com/dattalab/moseq2-app/blob/release/scripts/download_small_dataset.sh). This script is also available in the `scripts` folder in the `moseq2-app` folder when you clone the repository. Put the script in your desired location where you want to store the test data. In your Terminal, navigate to the directory where you want to keep the test data using `cd` (eg. `cd ./Desktop`). Then run:
```bash
<directory that has moseq2-app>/moseq2-app/scripts/download_small_dataset.sh
```
If `moseq2-app` is in the same directory as the one you want to keep the test data (eg. Desktop), after running `cd Desktop`, run the following command to download the data: 
```bash
./moseq2-app/scripts/download_small_dataset.sh
```

### Full Dataset
The full dataset contains 48 sessions of depth videos. In 24 sessions, the mice are injected with amphetamine and in the other 24 sessions, the mice are injected with saline. 

You can download the full dataset using [this download script](https://github.com/dattalab/moseq2-app/blob/release/scripts/download_full_dataset.sh). This script is also available in the `scripts` folder in the `moseq2-app` folder when you clone the repository. Put the script in your desired location where you want to store the test data. In your Terminal, navigate to the directory where you want to keep the test data using `cd` (eg. `cd ./Desktop`). Then run:
```bash
<directory that has moseq2-app>/moseq2-app/scripts/download_full_dataset.sh
```
If `moseq2-app` is in the same directory as the one you want to keep the test data (eg. Desktop), after running `cd Desktop`, run the following command to download the data: 
```bash
./moseq2-app/scripts/download_full_dataset.sh
```

### Extracted Full Dataset
The extracted full dataset contains the same 48 sessions as the full dataset. Processing depth videos, extract the regions of interest, and running the model could be resource-intensive and time-consuming so this dataset contains pre-extracted and pre-computed models for users to explore the interactive results widgets.

You can download the extracted full dataset using [this download script](https://github.com/dattalab/moseq2-app/blob/release/scripts/download_extracted_full_dataset.sh). This script is also available in the `scripts` folder in the `moseq2-app` folder when you clone the repository. Put the script in your desired location where you want to store the test data. In your Terminal, navigate to the directory where you want to keep the test data using `cd` (eg. `cd ./Desktop`). Then run:
```bash
<directory that has moseq2-app>/moseq2-app/scripts/download_extracted_full_dataset.sh
```
If `moseq2-app` is in the same directory as the one you want to keep the test data (eg. Desktop), after running `cd Desktop`, run the following command to download the data:  
```bash
./moseq2-app/scripts/download_extracted_full_dataset.sh
```

### Extracted Full Dataset with model results
The extracted full dataset contains the same 48 sessions as the full dataset but **the raw depth videos are not included**. This dataset doesn't include the raw depth vieos so it is much smaller. Processing depth videos, extract the regions of interest, and running the model could be resource-intensive and time-consuming so this dataset contains pre-extracted and pre-computed models for users to explore the interactive results widgets in the Analysis Visualization notebook.

You can download the extracted full dataset using [this download script](https://github.com/dattalab/moseq2-app/blob/release/scripts/download_extracted_model_results.sh). This script is also available in the `scripts` folder in the `moseq2-app` folder when you clone the repository. Put the script in your desired location where you want to store the test data. In your Terminal, navigate to the directory where you want to keep the test data using `cd` (eg. `cd ./Desktop`). Then run:
```bash
<directory that has moseq2-app>/moseq2-app/scripts/download_extracted_model_results.sh
```
If `moseq2-app` is in the same directory as the one you want to keep the test data (eg. Desktop), after running `cd Desktop`, run the following command to download the data:  
```bash
./moseq2-app/scripts/download_extracted_model_results.sh
```


## Good Extraction and Bad Extraction Example Sessions
We have provided 2 short testing sessions to exemplify what a good versus bad extraction looks like. 
- [An example of a good recording](https://storage.googleapis.com/moseq2-examples/good-session.tar.gz)
- [a bad example recording](https://storage.googleapis.com/moseq2-examples/bad-session.tar.gz)