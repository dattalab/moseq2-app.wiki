Follow this step-by-step guide to install and run MoSeq in a Docker container from a [Docker image](https://hub.docker.com/repository/docker/dattalab/moseq2). You can learn more about Docker images and containers in the [Docker Overview](https://docs.docker.com/get-started/overview/). 

To install the MoSeq2 package suite with Docker, you need to have Docker Desktop installed on your machine, create an account on [Docker Hub](https://hub.docker.com/) and sign in to Docker Desktop.
Email your Docker Hub username to <dattalab@hms.harvard.edu> to get access to the MoSeq2 Docker image.
We will then get back to you to confirm your access.

At the end of this tutorial, you will have a MoSeq2 Docker image to run containers with the MoSeq2 package suite.

## Step 1: Install and Launch Docker Desktop
Docker Desktop provides a graphical user interface (GUI) and more to interact with Docker images and containers. Launch Docker Desktop and go to the next step if it is already installed.

If you don't already have Docker Desktop installed on your machine, follow the [official documentation](https://docs.docker.com/desktop/windows/install/) to install Docker Desktop with WSL2 backend. Reboot the computer as instructed.

After installing, launch Docker Desktop. It takes a while for it to finish launching - wait for the bottom left area of the GUI to turn green, as shown in the image below.
![Docker Dashboard](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerimg1.jpg)

## Step 2: Sign in to Docker Desktop
The MoSeq2 Docker image is in a private repository so you will need to sign in to Docker Desktop to pull the image. Email <dattalab@hms.harvard.edu> to get access to the MoSeq image and sign in to Docker Desktop if you haven't already done so.

Sign in to Docker Desktop as shown in the image below.
![docker sign in](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_docker_signin.jpg)

## Step 3: Configure Docker Resource
<!---TODO: figure out minimum resource setting-->
Extraction and modeling steps in the MoSeq analysis pipeline can be resource-intensive.
We recommend you configure the resources available to the container to maximize performance.
It is possible to go to the next step if you don't want to configure resources, but we highly recommend it.

Click on the setting button and then click on the "Resources" tab to configure Docker resources to achieve good MoSeq Performance.
![Docker Setting](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockersetting.jpg)
If you have the available resources, we recommend the following setting:
CPU: 1
Memory: 20GB

![Docker Resource](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerresource.jpg)

Check out to [official Microsoft documention](https://docs.microsoft.com/en-us/windows/wsl/wsl-config#example-wslconfig-file) for an example`.wslconfig` file.

However, if you don't have the available resources, use the maximum amount of RAM and CPU cores available to you.
Changing the disk image size is unnecessary as the MoSeq2 docker image is a fixed size and doesn't need extra disk space.

## Step 4: Set up your base directory/data folder
Your base directory/data folder is a folder on your local computer that contains all the depth data you want to analyze for a given experiment and will contain results from the analysis pipeline. For example, you can create a folder on your Desktop called `example_data` and store your data there.

If you don't have any MoSeq data yet, please download the small example dataset [here](https://moseq-data.s3.amazonaws.com/small_test_ds.zip), the extracted full example dataset [here](https://moseq-data.s3.amazonaws.com/full_extracted_test_ds.zip), or extracted data with model results [here](https://moseq-data.s3.amazonaws.com/example_data_with_results.zip). You can find more information about the test data in the wiki [here](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data). **Unzip the dataset and the created folder will be your base directory/data folder.**

In a future step, the base directory/data folder will be mounted to the MoSeq2 Docker container so the data is available to the container. See the link on setting up [[directory structures|Directory Structures and yaml Files in MoSeq Pipeline]] to learn more about how to prepare your data for MoSeq2 analysis.

Alternatively, you can download our example test data using the Data Download Notebook in the container. The data will be downloaded into the base directory/data folder you mount to the container and you can see the downloaded dataset when you open the jupyter notebooks.

## Step 5: Pull (download) the MoSeq2 Docker image from the `dattalab` MoSeq2 repository
This is the actual step that pulls (downloads) the Docker image with the MoSeq2 package suite.

Click on the `Images` tab on the left, click on the `REMOTE REPOSITORIES` tab. 
![dockerremotebutton](https://github.com/dattalab/moseq2-app/blob/release/media/docker/remotebutton.jpg)

Select `dattalab` from the dropdown menu.

![dockerremote](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerremote.jpg)

Hover over the latest MoSeq2 Docker image and click PULL to pull (download) the MoSeq2 Docker image from `dattalab` moseq2 repository.

![dockerremotepull](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerremoteimg.jpg)
![dockerremotegif](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerpull.gif)

## Step 6: Create a container using the MoSeq2 Docker image
The MoSeq2 package suite is used within a container run from the MoSeq2 Docker image and the container is the environment you interact with.

Click on the `LOCAL` tab and you should see the `dattalab/moseq2` image downloaded to your local environment. Hover over the Docker image and click RUN to start running a container from the image.

![dockerrunimage](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerrun.png)

A popup window will open after you click RUN and you MUST configure the container settings in order to be able to use all of the MoSeq2 package suite functionality.

- `Container Name` sets the name of the container. You can name the container with whatever name of your choice. In the example below, we named the container "moseq".

- `Local Host` in `Ports` specifies the port used to connect to the Jupyter notebook. You can use any port that's not already in use. For simplicity, we recommend choosing "8888" or "12345". In the example below, we set it to be "12345".

- `Host Path` in `Volumes` mounts (connects) the data folder to the container. You can click the `...` in the text field to select the folder that contains your data. In the example below, the path points to `example_data` on the Desktop.

- `Container Path` in `Volumes` specifies the folder in the container that the data folder connects to. You **MUST** set the path to be "/data" like the example below, or the Docker container won't function correctly.


![dockercontainerconfig](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_dockerrunsetting.jpg)

## Step 7: Open the Jupyter notebooks
This step opens a browser to interact with the Jupyter notebooks to use the MoSeq2 package suite on your data.

Click on the `Containers/Apps` tab to locate the running container. Hover over the running container and click the `OPEN IN BROWSWER` button to open your browser and use the Jupyter notebooks. 

![containerrunning](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_containerrunning.jpg)
![containerruninggif](https://github.com/dattalab/moseq2-app/blob/release/media/docker/openbrowser.gif)

Input "moseq" as the password when Jupyter prompts you to input a password.

![jupyterpassword](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_jupyterpassword.jpg)

After inputting the password "moseq", you should see the contents of your local data folder and the MoSeq notebooks.

![jupyterhome](https://github.com/dattalab/moseq2-app/blob/release/media/docker/window_jupyterhome.jpg)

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
