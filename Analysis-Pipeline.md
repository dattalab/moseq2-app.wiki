## Overview
There are three ways to run the MoSeq analysis pipeline, which are Jupyter notebooks, CLI, and [Google Colab](https://colab.research.google.com/drive/1WV97_Ko7qu6-l8sE03DCG6SRxcua_3eX?usp=sharing). The Jupyter notebooks and CLI can be accessed through installation using Conda or the MoSeq2 Docker Image. The following sections contain instructions for Jupyter notebooks and CLI. Instructions for the Colab notebook are in the notebook. You can find more information about the directory structure and intermediate yaml files in the analysis pipeline [here](https://github.com/dattalab/moseq2-app/wiki/Directory-Structures-and-yaml-Files-in-MoSeq-Pipeline).


## Jupyter notebooks Instructions
### [MoSeq2 Extract Modeling Notebook](https://github.com/dattalab/moseq2-app/blob/release/notebooks/MoSeq2-Extract-Modeling-Notebook.ipynb)
- [MoSeq2 Extract Modeling Notebook Instructions](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Extract-Modeling-Notebook-Instructions)
  - [Project Setup](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Extract-Modeling-Notebook-Instructions#project-setup)
  - [Raw Data Extraction](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Extract-Modeling-Notebook-Instructions#raw-data-extraction)
  - [PCA](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Extract-Modeling-Notebook-Instructions#pca)
  - [AR-HMM Modeling](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Extract-Modeling-Notebook-Instructions#ar-hmm-modelling)

### [MoSeq2 Analysis Visualization Notebook](https://github.com/dattalab/moseq2-app/blob/release/notebooks/MoSeq2-Analysis-Visualization-Notebook.ipynb)
- [MoSeq2 Analysis Visualization Notebook Instructions](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Analysis-Visualization-Notebook-Instructions)
  - [Project Setup](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Analysis-Visualization-Notebook-Instructions#project-setup)
  - [Compute Syllable Statistics](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Analysis-Visualization-Notebook-Instructions#syllable-statistics)
  - [Interactive Syllable Labelling](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Analysis-Visualization-Notebook-Instructions#interactive-syllable-labelling)
  - [Interactive Syllable Statistics Graphing](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Analysis-Visualization-Notebook-Instructions#interactive-syllable-statistics-graphing)
  - [Syllable Transition Analysis](https://github.com/dattalab/moseq2-app/wiki/MoSeq2-Analysis-Visualization-Notebook-Instructions#syllable-transition-analysis)

### [Flip Classifier Training Notebook](https://github.com/dattalab/moseq2-app/blob/release/notebooks/Flip%20Classifier%20Training%20Notebook.ipynb)

## Command Line Interface Instructions
- [Command Line Interface for Extraction and Modeling](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Extraction-and-Modeling)
  - [Raw Data Extraction](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Extraction-and-Modeling#raw-data-extraction) 
  - [PCA](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Extraction-and-Modeling#pca) 
  - [AR-HMM Modeling](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Extraction-and-Modeling#ar-hmm-modeling)
- [Command Line Interface for Visualization](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Visualization)
  - [Get Best Fit Model](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Visualization#get-best-fit-model)
  - [Further Extraction Diagnostics](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Visualization#further-extraction-diagnostics)
  - [Plot Syllable Statistics](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Visualization#plot-syllable-statistics)
  - [Plot Syllable Transition Graphs](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Visualization#plot-syllable-transition-graphs)
## Which one do I use?

Below is a comparison of the two main MoSeq2 interfaces: the command line interface, and the Jupyter notebook.
You don't have to choose just one, as they can be used interchangably.

**Jupyter Notebook**
| Pros                                                    | Cons                                           |
|---------------------------------------------------------|------------------------------------------------|
| Easy to use                                             | Extract all sessions sequentially (slow)       |
| Shows both the code blocks and the output               | Doesn't support automation and parallelization |
| Comes with interactive widgets to analyze model results | Less tunable parameters than the CLI           |
<!-- TODO: text below is incorrect. you can also extract in parallel in the notebook, and CLI is not faster or more efficient -->
**Command Line Interface (CLI)**
| Pros                                                                      | Cons                                                          |
|---------------------------------------------------------------------------|---------------------------------------------------------------|
| Supports extracting sessions parallelly (fast)                            | Could be confusing for users that have never used a CLI       |
| Faster, more efficient, and more tunable parameters                       | Limited visualization capabilities and no interactive widgets |
| Could be used in bash scripts flexibly for automation and parallelization |                                                               |

If you are interested in using the CLI for extraction and modeling, but using the interactive widgets in the Jupyter notebooks to find parameters and analyze results interactively, you can find more information in [CLI extraction and modeling documentation](https://github.com/dattalab/moseq2-app/wiki/Command-Line-Interface-for-Extraction-and-Modeling) and [Interactive Model Results Exploration Notebook documentation](https://github.com/dattalab/moseq2-app/wiki/Interactive-Model-Results-Exploration-Notebook-Instructions).
## Useful Resources
- [Directory Structures and yaml Files in MoSeq Pipeline](https://github.com/dattalab/moseq2-app/wiki/Directory-Structures-and-yaml-Files-in-MoSeq-Pipeline)
  - [Directory Structures](https://github.com/dattalab/moseq2-app/wiki/Directory-Structures-and-yaml-Files-in-MoSeq-Pipeline#directory-structures)
  - [yaml Files in MoSeq Pipeline](https://github.com/dattalab/moseq2-app/wiki/Directory-Structures-and-yaml-Files-in-MoSeq-Pipeline#yaml-files-in-moseq-pipeline)
- [Google Colab](https://colab.research.google.com/drive/1WV97_Ko7qu6-l8sE03DCG6SRxcua_3eX?usp=sharing)
  
## Try Our Test Data
If you want to explore MoSeq functionalities, check out our [test data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data). 
