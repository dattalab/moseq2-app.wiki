This step-by-step guide walks you through installing MoSeq using conda. To install MoSeq, you need to have `curl`, `gcc-7`, `g++-7`, `git` and `Miniconda/Anaconda` installed on your machine.

## **Go to your Terminal to complete the following steps.**

## Step 1: Check if `curl` is installed
To check if you have `curl` in your environment, run:
```bash
curl
```
**If the command is not found**, there will be a message that says `curl not found`, you can run the following to install the curl package:
```bash
sudo apt update
sudo apt upgrade
sudo apt install curl
```

## Step 2: Check if `git` is installed
To check if you have `git` in your environment, run:
```bash
which git
```
**If the command is not found**, please visit the [official documentation](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git/) to install git.

## Step 3: Check if Anaconda/Miniconda is installed
To check if you have conda installed in your environment, run:
```bash
conda info
```
**If the command is not found**, there will be a message that says `conda: command not found`, run the following to install Miniconda:
```bash
curl -L https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -o "$HOME/miniconda3_latest.sh"
chmod +x $HOME/miniconda3_latest.sh  # turn script into excutable
$HOME/miniconda3_latest.sh
```
We recommend that you say **yes** when the installation prompt asks if you want to initialize Miniconda3. Or you can manually initialize conda by running `conda init`. Restart your Terminal for the changes to be effective. 

## Step 4: Check if `gcc` and `g++` are installed
To check if you have `gcc` and `g++`, run:
```bash
which gcc
which g++
```
<!---should say something about other gcc versions because on mac, gcc is already sufficient-->
**If either command is not found**, there will be a message that says `gcc/g++ not found`, you can run the following to install `gcc` and `g++`:
```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt install build-essential
sudo apt update
sudo apt install g++ -y
```

<!---Tell users to set the environment variable just in case-->
If `which gcc` and `which g++` is found, you should see something similar to `/usr/local/bin/gcc` and `/usr/local/bin/g++`. Run the following command to set the environment variables:
```bash
export CC="$(which gcc)"
export CXX="$(which g++)"
```
The two `export` commands have no outputs. If you like to see if the environment variables are correctly set, run and you should see the same paths as `which gcc` and `which g++`:
```
echo $CC
echo $CXX
```

## Step 5: Check if `gcc-7` and `g++-7` are installed and set necessary environment variables
To check if you have the correct version of `gcc-7` and `g++-7`, run:
```bash
which gcc-7
which g++-7
```

**If either command is not found**, there will be a message that says `gcc-7/g++-7 not found`, you can run the following to install `gcc-7` and `g++-7`:

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt install build-essential
sudo apt update
sudo apt -y install g++-7
```

If `which gcc-7` and `which g++-7` is found, you should see something similar to `/usr/local/bin/gcc-7` and `/usr/local/bin/g++-7`, and you are ready to set the environment variables. To set the environment variables, run:
```bash
export CC="$(which gcc-7)"
export CXX="$(which g++-7)"
```
The two `export` commands have no outputs. If you like to see if the environment variables are correctly set, run and you should see the same paths as `which gcc-7` and `which g++-7`:
```
echo $CC
echo $CXX
```

**Note: In some environments, having only `gcc` and `g++` is sufficient but we recommend that you install `gcc-7` and `g++-7` to ensure a reliable installation. If you can't get `gcc-7` and `g++-7` on your environment, please ensure you run the following command in the last step to set the environment variables:**
```bash
export CC="$(which gcc)"
export CXX="$(which g++)"
```

## Step 6: Clone (Download) the `moseq2-app` repository
To clone (download) `moseq2-app` repository and navigate to the directory, run
```bash
git clone -b release https://github.com/dattalab/moseq2-app.git
cd moseq2-app
```

**GitHub Authentication Notes:** `moseq2-app` is a private repository so you will be prompted to input your username and password running the code block above. If you don't have 2-Factor Authentication(2FA), you should input your GitHub username and log-in password. If you have 2FA enabled, please follow the [official documentation](https://docs.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa/accessing-github-using-two-factor-authentication#using-two-factor-authentication-with-the-command-line) to generate a personal token as your password, and input the token whenever you are prompted to input your password. 

_Don't know if you have 2FA enabled? If you get a message that says `fatal: Authentication failed for 'https://github.com/dattalab/moseq2-app/` after inputting your GitHub password and your login password, you should check out the [personal token documentation](https://docs.github.com/en/github/authenticating-to-github/securing-your-account-with-two-factor-authentication-2fa/accessing-github-using-two-factor-authentication#using-two-factor-authentication-with-the-command-line).)_

## Step 7: Create a Conda Environment Using `moseq2-env.yaml`
To create a Conda Environment using the MoSeq environment yaml file, run
```bash
# assuming you're in the moseq2-app directory
conda env create -n moseq2-app --file scripts/moseq2-env.yaml
```

## Step 8: Activate the Conda Environment and install `moseq2-app` and the Related Packages
```bash
# activate the new conda environment
conda activate moseq2-app
# assuming you're in the moseq2-app directory
./scripts/install_moseq2_app.sh
```
**Notes:** If you get any errors running that script, open the script in a text file and run each line of the script independently. This will help you (and us) figure out where the error is occurring.

## Step 9: Check If All the Related Packages are Successfully Installed
To check the versions of all the related packages, run
```
moseq2-extract --version
moseq2-pca --version
moseq2-model --version
moseq2-viz --version
```
The version number should be:
```
moseq2-extract == 1.0.0
moseq2-pca == 1.0.0
moseq2-model == 1.0.0
moseq2-viz == 1.0.0
```
## Try Our Test Data
Now you should have MoSeq installed in your environment. If you want to explore MoSeq functionalities, check out our [test data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data). 
