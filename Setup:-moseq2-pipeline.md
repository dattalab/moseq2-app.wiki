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

## GCC Installation and Version Setting
We're going to walk through the process of installing `gcc-7` but you can install any of the
supported versions listed above. Just replace `7` with the version you want to install.
__Accepted and tested gcc versions: 6, 7, 9, 10__

To check if you have `gcc-7`/`g++-7` is installed, run this command:
```bash
which gcc-7 # if you're on macOS
which gcc   # if you're on linux
```
You should expect to see a path to your gcc-7 installation, like this:
```bash
/usr/local/bin/gcc-7  # or /usr/bin/gcc
```

If gcc cannot be found, then follow these steps to install them for your respective OS:

#### For macOS:

1. Install [brew](https://brew.sh/), the macOS package manager, via their website.
2. Install the xcode command line tools. Command: `xcode-select --install`
**IMPORTANT: YOU CANNOT SKIP THIS STEP**. If you skip this step, you will see installation
errors for `cytoolz`, `autoregressive`, and `psutil`
3. Install gcc: `brew install gcc@7`

Confirm you have `gcc-7` installed by running:
```bash
which gcc-7
```

The following step is important installing the `moseq2-model` dependency.
Once you have confirmed gcc-7 is installed, run the next 2 commands to set
them as default gcc versions. You need to run these two commands for
the installation process only. Not every time you open a new terminal.

```bash
export CC="$(which gcc-7)"
export CXX="$(which g++-7)"
```

If you could not install MoSeq using `gcc-7`, try `gcc-10`: `brew install gcc@10`.
We've had success installing MoSeq with this `gcc` version too.
#### For WSL/Linux:

How to install on Ubuntu or Debian:
```bash
sudo apt update
sudo apt install build-essential
```
If you're using a different linux distribution, refer to their package manager to
install gcc.

The gcc version that's installed through `build-essential` should be able to compile
`moseq2-model`'s dependencies, and there are no extra steps you need to take to make
MoSeq recognize gcc (like you do for [macOS](#for-macos)).

Alternatively, you can also install `gcc-7.3` with `conda`:
```bash
# automatically sets CC/CXX after installing, too
conda install -c anaconda gcc_linux-64
conda install -c anaconda gxx_linux-64
```

### Git

To check if you have it installed, run `which git`. If it prints a path to git,
you have it installed. Otherwise, refer to the [official installation guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git/).

:bulb: **Helpful tip!** :bulb:

If you don't want to repeatedly type your GitHub username and password when installing
the MoSeq packages, you can set up `git` to temporarily remember them for 15 minutes.
```bash
git config --global credential.helper cache
```

#### Pre-installation instructions

- download the `moseq2-app` GitHub repository, and navigate to it:
```bash
git clone -b release https://github.com/dattalab/moseq2-app.git
cd moseq2-app
```
You'll be asked for your github username and password since this is a private repository.

- We recommend that you create a new [conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/concepts/environments.html) named `moseq2-app`:
```bash
# assuming you're in the moseq2-app directory:
conda env create -n moseq2-app --file scripts/moseq2-env.yaml
```
If you're already a conda master, feel free to install MoSeq in any environment you want.
Just make sure the dependencies described in `scripts/moseq2-env.yaml` are installed in
that environment.

- activate the new conda environment
```bash
conda activate moseq2-app
```

- If on a mac, link to the gcc compilers via 2 environment variables, like [we said
above](#for-macos) (remember to replace `7` with the gcc version you have)
```bash
export CC="$(which gcc-7)"
export CXX="$(which g++-7)"
```

#### Installing MoSeq

Make sure you're in the `moseq2-app` folder with your new conda environment activated
([see pre-installation instructions](#pre-installation-instructions))

Run:
```bash
./scripts/install_moseq2_app.sh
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
moseq2-app --version # 0.2.0
moseq2-extract --version # 0.7.0
moseq2-pca --version # 0.4.0
moseq2-model --version # 0.5.0
moseq2-viz --version # 0.5.0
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