## Overview

MoSeq2 installs from PyPI with `pip`. This page is the whole procedure: the
package, the notebooks, and how to launch Jupyter so the notebooks work.

**MoSeq2 1.4.3 is verified on Linux. macOS and Windows support is being
verified**, and this page gains their instructions once it is. If you are on
either and want to try anyway, everything below is the same.

## Install

You need Python 3.10 or newer on your system. Then:

```bash
python -m pip install moseq2-app
```

If you have several projects on your computer using Python, you may want to
install MoSeq2 into a fresh Python environment so its packages cannot collide
with theirs. One way to do that is
[conda](https://docs.conda.io/projects/conda/en/stable/user-guide/getting-started.html):

```bash
conda create -n moseq2-app "python>=3.10,<3.15"
conda activate moseq2-app
python -m pip install moseq2-app
```

Any environment with Python 3.10 or newer works just as well.

If a fresh install fails, or behaves differently, after one of MoSeq2's dependencies publishes a new release, you can install exactly the versions that release of MoSeq2 was tested with. Each release on GitHub carries one constraints file per operating system and Python version; pass yours to pip, for example `python -m pip install moseq2-app==1.5.0 -c https://github.com/dattalab/moseq2-app/releases/download/v1.5.0/constraints-linux-py3.12.txt`.

## Verification

```bash
moseq2-extract --version
moseq2-pca --version
moseq2-model --version
moseq2-viz --version
```

Each prints something of the form `version x.y.z`, three numbers separated by
dots.

**All four must print the same number.** The five packages are released
together at a single version, so four that disagree mean a partial install or a
partial upgrade. Install into a fresh environment if they do.

## Getting set up

The notebooks are not installed with the package. Download the two that make up
the pipeline:

- [MoSeq2-Extract-Modeling-Notebook.ipynb](https://raw.githubusercontent.com/dattalab/moseq2-app/release/notebooks/MoSeq2-Extract-Modeling-Notebook.ipynb)
- [MoSeq2-Analysis-Visualization-Notebook.ipynb](https://raw.githubusercontent.com/dattalab/moseq2-app/release/notebooks/MoSeq2-Analysis-Visualization-Notebook.ipynb)

Save them with your browser's **Save link as**. Use these links rather than the
GitHub page for each file: that page is HTML, and a saved copy of it named
`.ipynb` makes Jupyter report a corrupt notebook.

**Put the notebooks in the parent directory of your data**, the folder that
holds one subdirectory per depth recording. This is a requirement rather than a
convention: Jupyter will not serve a file outside the directory it was started
in, so the notebooks' interactive video widgets go blank if the data sits
somewhere else.

```
.
└── my_project/            ** put the notebooks here
    ├── session_1/
    ├   ├── depth.dat
    ├   ├── depth_ts.txt
    ├   └── metadata.json
    ...
    └── session_n/
```

## Launch

Change to the directory holding the notebooks, with the environment activated,
and start Jupyter:

```bash
conda activate moseq2-app
cd my_project
jupyter notebook --ServerApp.tornado_settings="{'websocket_max_message_size': 268435456}"
```

**Launch Jupyter from the activated environment.** Do not register the
environment as a Jupyter kernel instead. A registered kernel gives the notebook
the right Python, so imports work and everything looks correct, but it does not
put the environment's programs on your `PATH`, and the notebooks' first cell
runs `moseq2-extract --version` as a shell command. It fails with `command not
found`.

**The `--ServerApp.tornado_settings` flag is required.** Without it, the
syllable statistics and transition graph cells in the analysis notebook render
blank, with no error in Python and nothing in the browser console. Those plots
carry the syllable crowd movies inside them and run to tens of megabytes, past
Jupyter's default 10 MiB limit on a single message; the connection is dropped
and silently reopened, so it reads as slowness rather than failure.

256 MiB is headroom, not a measured requirement. The payload grows by roughly
2 MiB per syllable, so raise the number if your widgets are still blank on a
large model.

## Test data

Four datasets, downloadable directly:

- [small dataset](https://moseq-data.s3.amazonaws.com/small_test_ds.zip) — 20 raw depth recordings (zip 27.9 GB, uncompressed 30.2 GB)
- [extraction + model results only](https://moseq-data.s3.amazonaws.com/example_data_with_results.zip) — 48 extractions plus PCA and model results (zip 2.0 GB, uncompressed 2.6 GB)
- [full dataset](https://moseq-data.s3.amazonaws.com/full_test_ds.zip) — 48 raw depth recordings (zip 67.2 GB, uncompressed 72.7 GB)
- [full dataset + extraction](https://moseq-data.s3.amazonaws.com/full_extracted_test_ds.zip) — 48 raw recordings plus extractions, PCA and model results (zip 71 GB, uncompressed 77.8 GB)

See [Download Test Data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data)
for what each one contains.

## Upgrading

**If you have a working MoSeq2 installation, leave it alone.** Do not upgrade in
place, and especially not in the middle of a project.

**For a new setup, follow this page.** Three things to know:

- `pip install --upgrade moseq2-app` inside an older `moseq2-app` Conda
  environment fails. That environment is Python 3.7 and MoSeq2 1.4.0 requires
  3.10 or newer. Make a new environment instead.
- 1.4.0 is the first release on PyPI. There is no pip route to 1.3.1 or
  anything earlier.
- The notebooks are downloaded files and do not update with the package.
  Download them again when you upgrade.

## What's next?

Navigate over to the [Analysis Pipeline documentation](https://github.com/dattalab/moseq2-app/wiki/Analysis-Pipeline)
to learn about extracting, modeling, analyzing, and visualizing the data.
