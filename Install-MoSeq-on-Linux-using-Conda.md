This step-by-step guide walks you through installing MoSeq using conda. To install MoSeq, you need to have `curl`, `gcc-7`, `g++-7`, `git` and `Miniconda/Anaconda` installed on your machine.

## Step 0: Open your terminal application
The following steps all take place within the terminal.
Most Linux distributions support pressing the shorcut `ctrl+alt+T` to open a terminal. Otherwise, open up the dashboard and search for the terminal application. If you can't figure out how to open up terminal, a quick google search will have the information you're looking for.

## Step 1: Install `curl`
`curl` is used to download Anaconda and (optionally) the test data. You can skip this step if `curl` is already installed.
Check if you have `curl` by running the following in the terminal:
```bash
which curl
```
If you have `curl`, it should print out a path like `/usr/bin/curl`. Otherwise, you will see `curl not found`, and will need to install the curl package:
```bash
sudo apt update
sudo apt install curl
```

## Step 2: Install and configure `git`
To check if you have `git` in your environment, run:
```bash
which git
```
**If the command is not found**, there will be a message that says `git: command not found`, please visit the [official documentation](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git/) to install git.
<!-- TODO: add instructions for apt installing git -->

<!-- TODO: require users set up git credential helper -->

## Step 3: Install Anaconda/Miniconda
To check if you have conda installed in your environment, run:
```bash
conda info
```
**If the command is not found**, there will be a message that says `conda: command not found`, run the following to install Miniconda:
```bash
curl -L https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -o "$HOME/miniconda3_latest.sh"
chmod +x $HOME/miniconda3_latest.sh
$HOME/miniconda3_latest.sh
```
We recommend that you say **yes** when the installation prompt asks if you want to initialize Miniconda3. Or you can manually initialize conda by running `conda init`.

:exclamation: :grey_exclamation: **STOP!** :exclamation: :grey_exclamation: You must restart the terminal before continuing. Close the window, open a new one and move on to step 4. Restarting the terminal allows the new conda and python packages to be accessible by the terminal. This is important for [step 6](#step-6-create-a-conda-environment-using-moseq2-envyaml) and beyond. 

## Step 4: Check if `gcc` and `g++` are installed and set necessary environment variables
<!-- Add a description about why this step is important -->
To check if you have `gcc` and `g++`, run:
```bash
which gcc
which g++
```

**If either command is not found**, there will be a message that says `gcc/g++ not found`, you can run the following to install `gcc` and `g++`:
```bash
sudo apt update
sudo apt install build-essential
# sudo apt update
# sudo apt install g++ -y
```
<!-- I don't think we need the bottom two -->

Run the following to verify `gcc` and `g++` were installed:
```bash
which gcc
which g++
```

Like above, you should see something similar to `/usr/bin/gcc` and `/usr/bin/g++` if they were installed correctly.
Finally, make sure your `gcc` version is at least 6 or higher.
```bash
gcc --version
# gcc (Debian 10.2.1-6) 10.2.1 20210110
# Copyright (C) 2020 Free Software Foundation, Inc.
# This is free software; see the source for copying conditions.  There is NO
# warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```
In this example `gcc` is version `10.2.1`.

If your `gcc` version is lower than 6, proceed with the following installation steps at your own risk.


## Step 5: Clone (download) the `moseq2-app` repository
Clone `moseq2-app` repository from GitHub:
```bash
git clone -b release https://github.com/dattalab/moseq2-app.git
cd moseq2-app
```
<!-- flesh this out a bit more, making it clear -->
**GitHub Authentication Notes:** `moseq2-app` is a private repository so you will be prompted to input your username and password running the code block above. If you don't have 2-Factor Authentication(2FA), you should input your GitHub username and log-in password. If you have 2FA enabled, please follow the [official documentation](https://docs.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa/accessing-github-using-two-factor-authentication#using-two-factor-authentication-with-the-command-line) to generate a personal token as your password, and input the token whenever you are prompted to input your password. 

_Don't know if you have 2FA enabled? If you get a message that says `fatal: Authentication failed for 'https://github.com/dattalab/moseq2-app/` after inputting your GitHub password and your login password, you should check out the [personal token documentation](https://docs.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa/accessing-github-using-two-factor-authentication#using-two-factor-authentication-with-the-command-line).)_

## Step 6: Create a Conda Environment Using `moseq2-env.yaml`
To create a Conda Environment using the MoSeq environment yaml file, run
```bash
# assuming you're in the moseq2-app directory
conda env create -n moseq2-app --file scripts/moseq2-env.yaml
```

## Step 7: Activate the Conda Environment and install `moseq2-app` and the Related Packages
```bash
# activate the new conda environment
conda activate moseq2-app
# assuming you're in the moseq2-app directory
./scripts/install_moseq2_app.sh
```
**Notes:** If you get any errors running that script, open the script in a text file and run each line of the script independently. This will help you (and us) figure out where the error is occurring.

## Step 8: Check If All the Related Packages are Successfully Installed
To check the versions of all the related packages, run
```bash
moseq2-extract --version
# > prints moseq2-extract, version 1.0.1b0
moseq2-pca --version
# > prints moseq2-pca, version 1.0.1b0
moseq2-model --version
# > prints moseq2-model, version 1.0.1b0
moseq2-viz --version
# > prints moseq2-viz, version 1.0.2b0
```
If you get an error and the commands do not print something similar as shown above, you may have to restart the installation process.
<!-- TODO: refer to troubleshooting and tips for installation issues -->

## Try out MoSeq with some test data
Now you should have MoSeq installed in your environment. If you want to explore MoSeq functionalities, check out the guide for [downloading test data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data). 
