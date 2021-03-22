## Install Miniconda3

Miniconda is the preferred version to install because it only installs
the essentials. 
Check to see if Anaconda is already installed by running `conda info`.

If the command was not found, run the installation command found below.

On Linux and WSL:
```bash
curl -L https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -o "$HOME/miniconda3_latest.sh"
chmod +x $HOME/miniconda3_latest.sh  # turn script into excutable
$HOME/miniconda3_latest.sh
```
On MacOS:
```bash
curl -L https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh -o "$HOME/miniconda3_latest.sh"
chmod +x $HOME/miniconda3_latest.sh  # turn script into excutable
$HOME/miniconda3_latest.sh
```

We recommend that you say "yes" when the installation prompt asks if you want
to initialize Miniconda3 by running conda init.

**You will need to restart your terminal** and/or run `conda init` to initialize conda and
have it become recognized as a command. Congratulations, you've installed a new python
distribution as well as some essential tools, like `pip`, which you will use to
install other python packages.

### Git

To check if you have it installed, run `which git`. If it prints a path to git,
you have it installed. Otherwise, refer to the [official installation guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git/).

:bulb: **Helpful tip!** :bulb:

If you don't want to repeatedly type your GitHub username and password when installing
the MoSeq packages, you can set up `git` to temporarily remember them for 15 minutes.
```bash
git config --global credential.helper cache
```

## Pre-installation instructions

- download the `moseq2-app` GitHub repository, and navigate to it:
```bash
git clone -b release https://github.com/dattalab/moseq2-app.git
cd moseq2-app
```
You'll be asked for your github username and password since this is a private repository.

- We recommend that you create a new [conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/concepts/environments.html) named `moseq2-app` using the provided environment creation yaml file:

For Linux and WSL:
```bash
# assuming you're in the moseq2-app directory:
conda env create -n moseq2-app --file scripts/moseq2-env.yaml
```

For MacOS:
```bash
# assuming you're in the moseq2-app directory:
conda env create -n moseq2-app --file scripts/moseq2-env-osx.yaml
```

If you're already a conda master, feel free to install MoSeq in any environment you want.
Just make sure the dependencies described in `scripts/moseq2-env.yaml` are installed in
that environment.

- activate the new conda environment
```bash
conda activate moseq2-app
```

#### Installing MoSeq

Make sure you're in the `moseq2-app` folder with your new conda environment activated
([see pre-installation instructions](#pre-installation-instructions))

Run:
```bash
./scripts/install_moseq2_app.sh
```

If you get any errors running that script, open the script in a text file and run each line
of the script independently. This will help you (and us) figure out where the
error is occurring.

You can check that you have the correct dependency versions using the commands below:
```bash
moseq2-extract --version
moseq2-pca --version
moseq2-model --version
moseq2-viz --version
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