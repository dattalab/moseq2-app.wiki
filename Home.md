<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1oc0_0mlN0VTZEPMQTg_hnYAC87Lb58MI" />
</p>

<!---[![Build Status](https://app.travis-ci.com/dattalab/moseq2-app.svg?token=ptXpSa3Fp9PKqkxJDkDr&branch=dev)](https://app.travis-ci.com/dattalab/moseq2-app)-->
[![MoSeq Slack Channel](https://img.shields.io/badge/slack-MoSeq-blue.svg?logo=slack)](https://join.slack.com/t/moseqworkspace/shared_invite/zt-151x0shoi-z4J0_g_5rwJDlO1IfCU34A)
[![Documentation](https://img.shields.io/badge/docs-GitHub%20Wiki-blue)](https://github.com/dattalab/moseq2-app/wiki)
<!--[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1HuNAkXQRregcshDfg2FZzEmJ54-KbOTZ?usp=sharing)-->
## Overview

Welcome to the MoSeq2 Wiki!
MoSeq is a tool to extract mouse pose from depth video and model how pose evolves over time.
The documentation should reflect the latest version of MoSeq2.
If it does not, please [**submit an issue**](https://github.com/dattalab/moseq2-app/issues/new?assignees=&labels=bug&template=bug_report.md) describing where the documentation needs updating.
Please [join our Slack channel](https://join.slack.com/t/moseqworkspace/shared_invite/zt-151x0shoi-z4J0_g_5rwJDlO1IfCU34A)! Once you join you'll be able to talk to the MoSeq team directly for help or information and talk to other community members about how you use MoSeq.

Start here to learn more about how to use MoSeq for your experiments.
Please read through these guides before setting up MoSeq to gain familiarity with the pipeline.
Use the sidebar to navigate through the different topics related to MoSeq.
You can find a nice high-level overview of MoSeq in our [**README**](https://github.com/dattalab/moseq2-app/blob/release/README.md).
This wiki contains guides for:
- [Hardware setup for data acquisition](#hardware-setup-for-data-acquisition)
- [Documentation for data acquisition](#documentation-for-data-acquisition)
- [Steps for MoSeq2 installation](#steps-for-moseq2-installation)
  - [Installation via Docker](#installation-via-docker)
  - [Installation via Anaconda](#installation-via-anaconda)
- [Guides for running the MoSeq2 pipeline](#guides-for-running-the-moseq2-pipeline)
- [Upgrading MoSeq](#upgrading-moseq)
  - [Upgrading with Conda](#upgrading-with-conda)
    - [Upgrading the Jupyter notebooks](#upgrading-the-jupyter-notebooks)
  - [Upgrading with Docker](#upgrading-with-docker)
    - [Upgrading the Jupyter notebooks](#upgrading-the-jupyter-notebooks-1)
  - [Other tutorials and Resources](#other-tutorials-and-resources)

Many of MoSeq's interactive features require using a Jupyter notebook or JupyterLab. Please take some time to get familiar with these tools.
- [Jupyter notebook documentation](https://jupyter-notebook.readthedocs.io/en/latest/examples/Notebook/Notebook%20Basics.html)
- [JupyterLab documentation](https://jupyterlab.readthedocs.io/en/stable/user/interface.html)

Read below for an overview of MoSeq2's documentation.
You can find links for navigating the wiki in the sidebar too.

**Note:** the current version of MoSeq works with depth video only.
We hope to support other data types, such as keypoint tracking, in the future.

# Hardware setup for data acquisition 

Head to the [experiment setup](Experimental-Setup) page for links to
- [the bill of materials](Bill-of-Materials) for the acquisition cage
- [installation instructions](MoSeq-Cage)
- [recording bucket preparation](Moseq2-Bucket-Preparation)

# Documentation for data acquisition

Click the following link for instructions on how to use the acquisition software with the Kinect v2.
- [acquisition software documenation](https://github.com/dattalab/kinect2-nidaq/wiki)

We are currently working on testing the Azure Kinect acquistion pipeline and you can find the beta version and the documentation here:
- [Azure Kinect acquisition documentation](https://github.com/dattalab/azure-acquire)

# Steps for MoSeq2 installation
There are 2 options for using MoSeq:
- [Docker](#installation-via-docker) (recommended installation route)
- [Anaconda](#installation-via-anaconda) (recommended for experienced python users or HPC/SLURM users)
  <!--- [Google Colab](#colab-notebooks) (for trying out and exploring MoSeq)-->

Pick out the option that is most suitable for your needs.
However, we _strongly_ urge first-time users to install MoSeq2 via [Docker](#installation-via-docker).
You can also find this information on the [**MoSeq2 installation**](MoSeq2-Installation) page.

<!--## Colab notebooks
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1HuNAkXQRregcshDfg2FZzEmJ54-KbOTZ?usp=sharing)

This option is preferable for people just looking to play with MoSeq and get a feel for the pipeline. The colab notebooks are set up with some test data so that you can explore how data extraction and processing work.
Click the button above or follow [**this link**](https://colab.research.google.com/drive/1HuNAkXQRregcshDfg2FZzEmJ54-KbOTZ?usp=sharing) to get started.-->

## Installation via Docker
We strongly suggest this option for people new to using the terminal or new to programming.
Docker runs virtual containers with MoSeq2 pre-installed.
This means that once Docker is installed and you download the MoSeq2 Docker image, you'll be able to start using MoSeq2 immediately. Use the following links for platform-specific installation steps:
- [MacOS](Install-MoSeq-on-MacOS-using-Docker)
- [Windows](Install-MoSeq-on-Windows-using-Docker)

## Installation via Anaconda

We recommend the Anaconda installation route for users who have more experience with the command line, python, and virtual environments or users using a high-performance computing cluster.

This installation route uses the Anaconda environment and package manager to install a MoSeq2 environment.
Users have more flexibility with this method. 

Links for platform-specific installation steps are found here:
- [MacOS](Install-MoSeq-on-MacOS-using-Conda)
- [Windows (via WSL2)](Install-MoSeq2-on-Windows-using-Conda)
- [Linux](Install-MoSeq-on-Linux-using-Conda)

# Guides for running the MoSeq2 pipeline
After successfully installing MoSeq2, head on over to the [**pipeline documentation**](Analysis-Pipeline) to get familiar with the two main components of the MoSeq2 pipeline:
- extraction and modeling: via [**Jupyter notebooks**](MoSeq2-Extract-Modeling-Notebook-Instructions) or the [**command-line interface**](Command-Line-Interface-for-Extraction-and-Modeling)
- analysis: via [**Jupyter notebooks**](MoSeq2-Analysis-Visualization-Notebook-Instructions) or the [**command-line interface**](Command-Line-Interface-for-Extraction-and-Modeling)

# Upgrading MoSeq

## Upgrading with Conda

There are two routes for upgrading.
1. Navigate into the `moseq2-app` repository and pull the latest release with `git pull origin release`. Then run `pip install .` to re-install `moseq2-app`.
2. Create a new Conda environment and run through the [Conda installation steps](#Installation-via-Anaconda) from start to finish.

**NOTE:** Run route 1 with caution, as there is a slight possibility that it will mess up your current `moseq2` Conda environment.
If that happens, you'll have to delete your current environment any try the [Conda installation steps](#Installation-via-Anaconda) again.
Route 2 is the safer option.

### Upgrading the Jupyter notebooks

Rename the old Jupyter notebooks so you don't accidentally overwrite them, then copy the notebooks in the `moseq2-app` repository 

## Upgrading with Docker

To upgrade via Docker, look for the most recent Docker image under the `dattalab` remote repository and download it.
Set up a new container form this image and link it to your project folder.
See the [Docker installation steps](#Installation-via-Docker) for more details.

### Upgrading the Jupyter notebooks

If you want to update the MoSeq2 Jupyter notebooks, you must rename the notebooks currently in your project folder or move them in a folder.
Running the Docker container will automatically copy the new notebooks over to your project folder **only if it doesn't find files with the same name**.

## Other tutorials and Resources

Other tutorials:
- [Download test data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data)
- [Video tutorials](https://github.com/dattalab/moseq2-app/wiki/Tutorials#video-tutorials)

Resources:
- [Troubleshooting and rips](https://github.com/dattalab/moseq2-app/wiki/Troubleshooting-and-Tips) 
- [Developer guidelines](https://github.com/dattalab/moseq2-app/wiki/MoSeq-Developer-Guidelines)
- [Review existing issues](https://github.com/dattalab/moseq2-app/issues)
- [Submit a bug report](https://github.com/dattalab/moseq2-app/issues/new/choose)


---
**Latest versions**
 - `moseq2-extract==1.1.2`
 - `moseq2-pca==1.1.3`
 - `moseq2-model==1.1.2`
 - `moseq2-viz==1.2.0`
 - `moseq2-app==1.2.0`

***

*MoSeq2 logo by Sigrid Knemeyer*