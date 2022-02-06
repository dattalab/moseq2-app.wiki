<!-- Decribe the goals of this wiki page -->
Follow this step-by-step guide to install and run MoSeq inside a Docker container.
You can learn more about Docker from [Docker's documentation](https://docs.docker.com/get-started/overview/).
Learn more about the differences between a Docker images and containers [here](https://docs.docker.com/get-started/overview/#docker-objects).
If you run into any problems, refer to the [troubleshooting](Installation-Troubleshooting) section to see if we have a solution.

<!-- Describe the requirements to go through this wiki page -->
### Docker installation prerequisites
Before following this installation guide, you must complete the following prerequisites:
1. create an account with [Docker Hub](https://hub.docker.com/signup)
2. Email your Docker Hub email address and username to <dattalab@hms.harvard.edu>
3. Wait for us to add you to our private Docker repository and email you back
In order to get access to the MoSeq2 Docker image.

If you would like to try out MoSeq2 but don't have any data, download one of our multiple datasets using [[the file download guide|Download Test Data]] before installing Docker and MoSeq2.

At the end of this tutorial, you should have created a MoSeq2 Docker container to run the MoSeq2 package suite.

## Step 0: Set up Windows subsystem for linux (WSL2)

**IMPORTANT: make sure your computer is backed up before starting the MoSeq installation process!**

Follow [this guide](https://docs.microsoft.com/en-us/windows/wsl/install) from Microsoft to install WSL.
Importantly, you will need to upgrade WSL from WSL1 to 2 (see [link](https://docs.microsoft.com/en-us/windows/wsl/install#upgrade-version-from-wsl-1-to-wsl-2)).
In order to get WSL installed correctly, you may need to enable some virtualization features.
First, you need ensure virtualization is enabled in the BIOS.
Opening the BIOS is dependent on the computer you have. Search online to find instructions for your computer model.
Then, you need to enable virtualization in Windows. See these references for more information:
- [Docker's troubleshooting guide](https://docs.docker.com/desktop/windows/troubleshoot/#virtualization)
- [From Microsoft's site](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)

## Step 1: Install and Launch Docker Desktop
Docker Desktop provides a graphical user interface (GUI) and more to interact with Docker images and containers.
Follow the [official documentation](https://docs.docker.com/desktop/windows/install/) to install Docker Desktop with WSL2 backend. Reboot the computer as instructed.

After installing, launch Docker Desktop. It takes a while for it to finish launching - wait for the bottom left area of the GUI to turn green, as shown in the image below.
![Docker Dashboard](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerimg1.jpg)

## Step 2: Sign in to Docker Desktop
The MoSeq2 Docker image is in a private repository so you will need to sign in to Docker Desktop to pull the image.
Make sure you follow the [[Docker installation prerequisites]] to get access to the MoSeq image. Then, sign in to Docker Desktop.

Sign in to Docker Desktop as shown in the image below.
![docker sign in](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_docker_signin.jpg)

## Step 3: Configure Docker Resource
Extraction and modeling steps in the MoSeq analysis pipeline can be resource intensive.
We recommend you configure the resources available to WSL2 to maximize performance.
It is possible to go to the next step if you don't want to configure resources, but we highly recommend it.

To configure resources, you must create a `.wslconfig` file in your [user profile directory](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#wslconfig).
Add the `memory` and `processors` sections to this file, specifying how much memory and how many CPU processors you want.
See the example in the [official Microsoft documentation](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#example-wslconfig-file).
A more minimal example is below:
```bash
[wsl2] # this line is necessary to tell WSL2 where to look for configuration settings
memory=4GB
processors=4
```

We recommend at least 4GB of memory and 1 processor, but more is always better.

## Step 4: Set up your base directory/data folder
The base directory/data folder is a folder on your local computer that should contain the depth data you want to analyze for a given experiment and the analysis results are stored in this folder.

If you downloaded one of our test datasets, you can use the downloaded folder as the base directory.
If you want to download one of our datasets, [[refer to our download guide|Download Test Data]] for more information, then come back here once you've downloaded and decompressed the data.

In [step 6](#step-6-create-a-container-using-the-moseq2-docker-image), the base directory/data folder will be mounted to the MoSeq2 Docker container so the data is available to the container.
See the link on setting up [[directory structures|Directory Structures and yaml Files in MoSeq Pipeline]] to learn more about data should be organized for MoSeq2 analysis.


Alternatively, you can download our example test data using the Data Download Notebook in the container. The data will be downloaded into the base directory/data folder you mount to the container and you can see the downloaded dataset when you open the jupyter notebooks.

## Step 5: Pull (download) the MoSeq2 Docker image from the `dattalab` MoSeq2 repository
This is the actual step that pulls (downloads) the Docker image with the MoSeq2 package suite. If you already have an MoSeq Docker image locally, the following steps will overwrite the existing local image.

Click on the `Images` tab on the left, click on the `REMOTE REPOSITORIES` tab. 
![dockerremotebutton](https://github.com/dattalab/moseq2-app/blob/release/media/docker/remotebutton.jpg)

Select `dattalab` from the dropdown menu.

![dockerremote](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerremote.jpg)

Hover over the latest MoSeq2 Docker image with TAG `latest` and click PULL to pull (download) the MoSeq2 Docker image from `dattalab` moseq2 repository.

![dockerremotepull](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerremoteimg.jpg)
![dockerremotegif](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerpull.gif)

Note:
If you have an existing MoSeq2 Docker image, pulling a new image from `dattalab` will update the existing image with the new image, if the tags (version names) are the same. Below we show an example of the message after pulling the new image from `dattalab` in `REMOTE REPOSITORIES` and the new image is the same as the existing image.
![imageupdate](https://github.com/dattalab/moseq2-app/blob/release/media/docker/imageupdate.jpg)

Two images can co-exist if the the tags (version names) are different. Below we show an example of two versions of MoSeq2 Docker images (v1.0.1beta and v1.0.2beta) existing locally at the same time. You can find all the previous stable versions of oSeq2 Docker images in `dattalab/moseq2` on [dockerhub](https://hub.docker.com/repository/docker/dattalab/moseq2).

![twoversions](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockertagname.jpg)

Alternatively, you can remove the docker image before you pull a new MoSeq2 Docker image from `dattalab` in `REMOTE REPOSITORIES`.

![dockerdeltepull](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerdelete%2Bpull.gif)

## Step 6: Create a container using the MoSeq2 Docker image
A container is a runnable instance of a Docker image.
Create a container from the Docker image to run the MoSeq2 package suite on your data.

Click on the `LOCAL` tab and you should see the `dattalab/moseq2` image downloaded to your local environment. Hover over the Docker image and click RUN to start running a container from the image.

![dockerrunimage](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerrun.png)

A popup window will open after you click RUN and you **MUST** configure the container settings in order to be able to use all of the MoSeq2 package suite functionality.

- `Container Name` sets the name of the container. You can name the container with whatever name of your choice. In the example below, we named the container "moseq".

- `Local Host` in `Ports` specifies the port used to connect to the Jupyter notebook. You can use any port that's not already in use. For simplicity, we recommend choosing "8888" or "12345". In the example below, we set it to be "12345".

- `Host Path` in `Volumes` mounts (connects) the data folder to the container. You can click the `...` in the text field to select the folder that contains your data. In the example below, the path points to `example_data` on the Desktop.

- `Container Path` in `Volumes` specifies the folder in the container that the data folder connects to. You **MUST** type "/data" into the input box like the example below, or the Docker container won't function correctly.


![dockercontainerconfig](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerrunsetting.jpg)

## Step 7: Open the Jupyter notebooks
This step opens a browser to interact with the Jupyter notebooks to use the MoSeq2 package suite on your data.

Click on the `Containers/Apps` tab to locate the running container. Hover over the running container and click the `OPEN IN BROWSWER` button to open your browser and use the Jupyter notebooks. 

![containerrunning](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_containerrunning.jpg)
![containerruninggif](https://github.com/dattalab/moseq2-app/blob/release/media/docker/openbrowser.gif)

Input "moseq" as the password when Jupyter prompts you to input a password.

![jupyterpassword](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_jupyterpassword.jpg)

After inputting the password "moseq", you should see:
1. 4 MoSeq notebooks (files with the extension `.ipynb`) that were copied into your data folder
2. the contents of your local data folder. In the example shown below, the data folder contains 20 recording sessions from our [["small dataset" example|Download Test Data]].

![jupyterhome](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_jupyterhome.jpg)

Click on one of the notebooks to start running it and to try using MoSeq2 package suite!
## Step 8: [Optional] Use the command-line interface (CLI) from the container
The container includes the CLI in the MoSeq2 package suite if you also want to use the CLI tools. Open a Command Prompt or a PowerShell and run the following command to start a `bash` shell from a running container:
```bash
docker exec -it <container name> /bin/bash
```
In our example, we named our container "moseq", so we run the following command to start a `bash` shell:
```bash
docker exec -it moseq /bin/bash
```

![cliterminal](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_cliterminal.png)
Alternatively, you can hover over the running container and click the `CLI` button to open a `sh` shell.

![cli](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_cli_button.jpg)

You can verify that all the MoSeq2 related packages are in the container by checking the version number of each package. You can print the version number of each package by running the following commands:
```bash
moseq2-extract --version
# moseq2-extract, version 1.0.1b0
moseq2-pca --version
# moseq2-pca, version 1.0.1b0
moseq2-model --version
# moseq2-model, version 1.0.1b0
moseq2-viz --version
# moseq2-viz, version 1.0.2b0
```

## Step 9: Stopping the container
Exit/stop the container when you are done with your extraction or analysis session by clicking the STOP button.

![dockerstop](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerstop.jpg)

You can restart the container and pick up where you left off by clicking the START button.

![dockerstart](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerstart.jpg)

## Removing containers and images
You can see all the running containers and images on Docker Dashboard.

If you need to delete your containers, go to the `Containers/Apps` tab and click the trash can to delete the container.

![delete](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerdashboard.jpg)

You can pull the latest version of the MoSeq container image or delete the image in the following window.
![Docker Image Overview](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerimglist.jpg)

## Try out MoSeq with some test data
Now you should have MoSeq installed in your environment. If you want to explore MoSeq functionalities, check out the guide for [[downloading test data|Download Test Data]]. 
