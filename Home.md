<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1oc0_0mlN0VTZEPMQTg_hnYAC87Lb58MI" />
</p>

<!---[![Build Status](https://app.travis-ci.com/dattalab/moseq2-app.svg?token=ptXpSa3Fp9PKqkxJDkDr&branch=dev)](https://app.travis-ci.com/dattalab/moseq2-app)-->
[![MoSeq Slack Channel](https://img.shields.io/badge/slack-MoSeq-blue.svg?logo=slack)](https://join.slack.com/t/moseqworkspace/shared_invite/zt-151x0shoi-z4J0_g_5rwJDlO1IfCU34A)
[![Documentation](https://img.shields.io/badge/docs-GitHub%20Wiki-blue)](https://github.com/dattalab/moseq2-app/wiki)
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
- [Guides for running the MoSeq2 pipeline](#guides-for-running-the-moseq2-pipeline)
- [Upgrading MoSeq](#upgrading-moseq)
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

```bash
python -m pip install moseq2-app
```

Python 3.10 or newer is the only prerequisite. If you run several Python
projects on the same computer, you may want a fresh environment for MoSeq2;
the installation page shows how with conda.

The notebooks are downloaded rather than installed, and Jupyter needs one
flag for the interactive widgets to render.
The [**MoSeq2 installation**](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Installation) page carries all of it.

Verified on Linux. macOS and Windows support is being verified.

# Guides for running the MoSeq2 pipeline
After successfully installing MoSeq2, head on over to the [**pipeline documentation**](Analysis-Pipeline) to get familiar with the two main components of the MoSeq2 pipeline:
- extraction and modeling: via [**Jupyter notebooks**](MoSeq2-Extract-Modeling-Notebook-Instructions) or the [**command-line interface**](Command-Line-Interface-for-Extraction-and-Modeling)
- analysis: via [**Jupyter notebooks**](MoSeq2-Analysis-Visualization-Notebook-Instructions) or the [**command-line interface**](Command-Line-Interface-for-Extraction-and-Modeling)

# Upgrading MoSeq

If you have a working installation, leave it alone, and especially do not
upgrade in the middle of a project. For a new setup, follow the
[**installation page**](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Installation); its Upgrading section covers why an
existing Python 3.7 environment cannot be upgraded in place and what to do
instead.

## Other tutorials and Resources

Other tutorials:
- [Download test data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data)
- [Video tutorials](https://github.com/dattalab/moseq2-app/wiki/Tutorials#video-tutorials)

Resources:
- [Installation troubleshooting](https://github.com/dattalab/moseq2-app/wiki/Installation-Troubleshooting)
- [Analysis troubleshooting](https://github.com/dattalab/moseq2-app/wiki/Analysis-Troubleshooting)
- [Developer guidelines](https://github.com/dattalab/moseq2-app/wiki/MoSeq-Developer-Guidelines)
- [Review existing issues](https://github.com/dattalab/moseq2-app/issues)
- [Submit a bug report](https://github.com/dattalab/moseq2-app/issues/new/choose)


---
**Latest version:** the five MoSeq2 packages are released together at one version, listed on [moseq2-app's PyPI page](https://pypi.org/project/moseq2-app/).

***

*MoSeq2 logo by Sigrid Knemeyer*