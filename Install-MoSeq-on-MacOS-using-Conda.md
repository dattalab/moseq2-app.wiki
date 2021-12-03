This step-by-step guide walks you through installing MoSeq using conda. To install MoSeq, you need to have `curl`, `gcc-7`, `g++-7`, `git`, and `Miniconda/Anaconda` installed on your machine.

## **Go to your Terminal to complete the following steps.**

## Step 1: Check if `curl` is installed
To check if you have `curl` in your environment, run:
```bash
curl
```
`curl` is in your environment if you see the following message.
```
curl: try 'curl --help' or 'curl --manual' for more information
```

MacOS should come with `curl`. If the command is not found, there will be a message that says `curl not found`, you may need to seek additional resources to install `curl`. 

## Step 2: Check if `git` is installed
To check if you have `git` in your environment, run:
```bash
which git
```
**If the command is not found**, there will be a message that says `git: command not found`, plese visit the [official documentation](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git/) to install git.

## Step 3: Check if Anaconda/Miniconda is installed
To check if you have conda installed in your environment, run:
```bash
conda info
```
**If the command is not found**, there will be a message that says `conda: command not found`, run the following to install Miniconda:
```bash
curl -L https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh -o "$HOME/miniconda3_latest.sh"
chmod +x $HOME/miniconda3_latest.sh
$HOME/miniconda3_latest.sh
```
We recommend that you say **yes** when the installation prompt asks if you want to initialize Miniconda3. Or you can manually initialize conda by running `conda init`. **Restart your Terminal for the changes to be effective.** 

## Step 4: Check if `gcc-7` and `g++-7` are installed and set necessary environment variables
To check if you have the correct version of `gcc-7` and `g++-7`, run:
```bash
which gcc-7
which g++-7
```
**If either command is not found**, there will be a message that says `gcc-7/g++-7 not found`, we recommend using [homebrew](https://brew.sh/) to install the `gcc-7` and `g++-7`. Please check out [the official documentation for homebrew](https://brew.sh/) if you don't have `homebrew` in your environment. 

you can run the following to install `gcc-7` and `g++-7`:
```bash
brew install gcc@7
```
If `which gcc-7` and `which g++-7` is found, you should see something similar to `/usr/local/bin/gcc-7` and `/usr/local/bin/g++-7`, and you are ready to set the environment variables. To set the environment variables, run:
```bash
export CC="$(which gcc-7)"
export CXX="$(which g++-7)"
```
The two `export` commands have no outputs. If you like to see if the environment variables are correctly set, run the following commands and you should see the same paths as `which gcc-7` and `which g++-7`:
```
echo $CC
echo $CXX
```

## Step 5: Clone (Download) the `moseq2-app` repository
To clone (download) `moseq2-app` repository and navigate to the directory, run
```bash
git clone -b release https://github.com/dattalab/moseq2-app.git
cd moseq2-app
```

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
```
moseq2-extract --version
moseq2-pca --version
moseq2-model --version
moseq2-viz --version
```
The version number should be:
```
moseq2-extract == 1.0.1beta
moseq2-pca == 1.0.1beta
moseq2-model == 1.0.1beta
moseq2-viz == 1.0.2beta
```

## Common failure modes
**GitHub authentication errors**
_I input my GitHub password but I run into authentication errors_
You may need to follow the [official documentation](https://docs.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa/accessing-github-using-two-factor-authentication#using-two-factor-authentication-with-the-command-line) to generate a personal token as your password and input the token whenever you are prompted to input your password. You may want to save the personal token somehow because you will be prompted to input the token in both step 5 and step 7.

_I am not able to install `autoregressive` and `pyshmm`_
Repeat step 4 and make sure you have `gcc-7` and `g++-7` in your environment and the paths should be exported using the following command:
```bash
export CC="$(which gcc-7)"
export CXX="$(which g++-7)"
```
Run the following commands to check if the environment variables are correctly set:
```bash
echo $CC
echo $CXX
```

## Try Our Test Data
Now you should have MoSeq installed in your environment. If you want to explore MoSeq functionalities, check out our [test data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data). 
