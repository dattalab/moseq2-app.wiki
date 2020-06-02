## Install Miniconda3
First, you will need to download and install the [Miniconda3 environment from Continuum Analytics](https://conda.io/miniconda.html) for Linux.

Get the *>=Python 3.6* version for your operating system. If you're a Windows user, download [Ubuntu from the Microsoft Store](https://www.microsoft.com/en-us/p/ubuntu/9nblggh4msv6?activetab=pivot:overviewtab). Now you can run the same bash installer for all platforms (Windows, MacOS, and Linux). 

On Mac/Linux,

```sh
# downloads the anaconda installer
curl https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -o "$HOME/miniconda3_latest.sh"
# makes the installer an executable
chmod +x $HOME/miniconda3_latest.sh
# run the installer
$HOME/miniconda3_latest.sh -b -p $HOME/miniconda3
```

On Windows WSL,
```sh
sudo apt-get update
sudo apt-get install git build-essential curl libxrender-dev libsm6 libglib2.0-0
# downloads the anaconda installer
curl https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -o "$HOME/miniconda3_latest.sh"
# makes the installer an executable
chmod +x $HOME/miniconda3_latest.sh
# run the installer
$HOME/miniconda3_latest.sh -b -p $HOME/miniconda3
```

Then add the appropriate lines to your `.bashrc` file (or `.bash_profile` on a Mac)

```sh
cat >> ~/.bashrc << END
PATH=\$HOME/miniconda3/bin:\$PATH
END
source $HOME/.bashrc
```

## Create conda environment and install dependencies
Then create a new virtual environment called `moseq2` using `conda` and activate it,

```sh
conda create -n "moseq2" python=3.6 -y
source activate moseq2
```

Make sure you install ffmpeg in the `moseq2` environment, since the pipeline makes heavy use of it.  

```sh
conda install -c conda-forge ffmpeg 
```

### Ensure the Correct Version of GCC-7/G++-7 is Defaulted
To check if you have gcc-7/g++-7 is installed, run this command: `which gcc-7`.
You should expect to see an outputted path to your gcc-7 installation, like this: `/usr/local/bin/gcc-7`

If gcc-7/g++-7 cannot be found, then follow these steps to install them for your respective OS, otherwise only run the last step to set them as default:

For MacOS/Linux:
 - You can use [brew](https://brew.sh/) to install gcc by running these commands:
```bash
xcode-select --install # Download the latest version of Xcode if you don't already have it
brew install gcc@7
```

For WSL/Ubuntu, run:
```sh
sudo apt-get install -y software-properties-common python-software-properties
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt update
sudo apt install g++-7 -y
```

Finally, for all platforms:
 - Once you have gcc-7 installed and is confirmed by running `which gcc-7`/`which g++-7`, run the next 2 commands
to set them as default gcc versions.

```bash
export CC="$(which gcc-7)"
export CXX="$(which g++-7)"
```

### Installing the MoSeq2 repositories (Latest)

As of version 0.1.2, you can install everything directly from github via pip,

```bash
conda activate moseq2
pip install --upgrade pip
pip install git+https://github.com/dattalab/moseq2-extract.git@release
pip install git+https://github.com/dattalab/moseq2-pca.git@release
pip install git+https://github.com/dattalab/moseq2-model.git@release
pip install git+https://github.com/dattalab/moseq2-viz.git@release
pip install git+https://github.com/dattalab/moseq2-batch.git@release
```
## Check Installed Packages

To test that the software works run,

```sh
moseq2-extract --help
```
You should see the commands available to you. To see the variety of options available for each command, e.g. `extract`,

```sh
moseq2-extract extract --help
```

To check the installed version, run:
```sh
moseq2-extract version
```

## Troubleshooting

If you are using the WSL you may need to upgrade numpy (you can safely ignore the warnings here),

```sh
pip install --upgrade numpy
```

On some HPC environments running CentOS you may notice an error related to LibSM, if you see this run,

```sh
sudo yum install libSM
```

For HPC environments running Ubuntu with the same LibSM error:

```sh
sudo apt-get update
sudo apt-get install libsm-dev
```