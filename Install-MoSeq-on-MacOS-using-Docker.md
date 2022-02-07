<!-- Decribe the goals of this wiki page -->
Follow this step-by-step guide to install and run MoSeq inside a Docker container.
You can learn more about Docker from [Docker's documentation](https://docs.docker.com/get-started/overview/).
Learn more about the differences between a Docker images and containers [here](https://docs.docker.com/get-started/overview/#docker-objects).
If you run into any problems, refer to the [troubleshooting](Installation-Troubleshooting) section to see if we have a solution.

:exclamation: Note: If your MacBook has M1 chip (You can find what chip you MacBook has by going to About This Mac - Overview), the performance may be poor and we recommand that you use a MacBook with Intel chip or [install MoSeq on Linux in remote computing environment using Conda](https://github.com/dattalab/moseq2-app/wiki/Install-MoSeq-on-Linux-using-Conda).


<!-- Describe the requirements to go through this wiki page -->
To follow this installation guide, you must:
1. create an account with [Docker Hub](https://hub.docker.com/signup)
2. Email your Docker Hub email address and username to <dattalab@hms.harvard.edu>
3. Wait for us to add you to our private Docker repository and email you back
In order to get access to the MoSeq2 Docker image.

If you would like to try out MoSeq2 but don't have any data, download one of our multiple datasets using [[the file download guide|Download Test Data]] before installing Docker and MoSeq2.

At the end of this tutorial, you should have created a MoSeq2 Docker container to run the MoSeq2 package suite.

## Step 1: Install and Launch Docker Desktop
Docker Desktop provides a graphical user interface (GUI) and more to interact with Docker images and containers. Launch Docker Desktop and go to the next step if it is already installed.

If you don't already have Docker Desktop installed on your machine, follow the [official documentation](https://docs.docker.com/get-started/) to install Docker Desktop. 

After installing, launch Docker Desktop. It takes a while for it to finish launching - wait for the bottom left area of the GUI to turn green, as shown in the image below.
![Docker Dashboard](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerimg1.jpg)

## Step 2: Sign in to Docker Desktop
The MoSeq2 Docker image is in a private repository, so you will need to sign in to Docker Desktop to pull the image. Email <dattalab@hms.harvard.edu> to get access to the MoSeq image and sign in to Docker Desktop if you haven't already done so.

Sign in to Docker Desktop as shown in the image below.
![docker sign in](https://github.com/dattalab/moseq2-app/blob/release/media/docker/docker_signin.jpg)

## Step 3: Configure Docker Resources
<!---TODO: figure out minimum resource setting-->
Extraction and modeling steps in the MoSeq analysis pipeline can be resource-intensive.
We recommend you configure the resources available to the container to maximize performance.
It is possible to go to the next step if you don't want to configure resources, but we highly recommend it.

Click on the "Settings" icon and then click on the "Resources" tab to configure Docker resources to achieve good MoSeq performance.
![Docker Setting](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockersetting.jpg)
If you have the available resources, we recommend the following settings:

![Docker Resource](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerresource.jpg)
However, if you don't have the available resources, use the maximum amount of RAM and CPU cores available to you.
Changing the disk image size is unnecessary as the MoSeq2 docker image is a fixed size and doesn't need extra disk space.

## Step 4: Set up your base directory/data folder
The base directory/data folder is a folder on your local computer that should contain the depth data you want to analyze for a given experiment and the analysis results are stored in this folder.

If you downloaded one of our test datasets, you can use the downloaded folder as the base directory.
If you want to download one of our datasets, [[refer to our download guide|Download Test Data]] for more information, then come back here once you've downloaded and decompressed the data.

In [step 6](#step-6-create-a-container-using-the-moseq2-docker-image), the base directory/data folder will be mounted to the MoSeq2 Docker container so the data is available to the container.
See the link on setting up [[directory structures|Directory Structures and yaml Files in MoSeq Pipeline]] to learn more about data should be organized for MoSeq2 analysis.

Alternatively, you can download our example test data using the Data Download Notebook in the container. The data will be downloaded into the base directory/data folder you mount to the container and you can see the downloaded dataset when you open the jupyter notebooks.

## Step 5: Pull (download) the MoSeq2 Docker image from the `dattalab` MoSeq2 repository
This is the actual step that pulls (downloads) the Docker image with the MoSeq2 package suite. 

Click on the `Images` tab on the left, click on the `REMOTE REPOSITORIES` tab. 
![docker click image](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerimage_click.jpg)
![dockerremotebutton](https://github.com/dattalab/moseq2-app/blob/release/media/docker/remotebutton.jpg)

Select `dattalab` from the dropdown menu.
![dockerremote](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerremote.jpg)

Hover over the MoSeq2 Docker image that with TAG `latest` and click PULL to pull (download) the MoSeq2 Docker image from `dattalab` moseq2 repository.

![dockerremotepull](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerremoteimage.jpg)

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

![dockerrunimage](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerrun.jpg)

A popup window will open after you click RUN and you **MUST** configure the container settings in order to be able to use all of the MoSeq2 package suite functionality.

- `Container Name` sets the name of the container. You can name the container with whatever name of your choice. In the example below, we named the container "moseq".

- `Local Host` in `Ports` specifies the port used to connect to the Jupyter notebook. You can use any port that's not already in use. For simplicity, we recommend choosing "8888" or "12345". In the example below, we set it to be "12345".

- `Host Path` in `Volumes` mounts (connects) the data folder to the container. You can click the `...` in the text field to select the folder that contains your data. In the example below, the path points to `example_data` on the Desktop.

- `Container Path` in `Volumes` specifies the folder in the container that the data folder connects to. You **MUST** type "/data" into the input box like the example below, or the Docker container won't function correctly.

![dockercontainerconfig](https://github.com/dattalab/moseq2-app/blob/release/media/docker/containerrunsetting.jpg)

## Step 7: Open the Jupyter notebooks
This step opens a browser to interact with the Jupyter notebooks to use the MoSeq2 package suite on your data.

Click on the `Containers/Apps` tab to locate the running container. Hover over the running container and click the `OPEN IN BROWSWER` button to open your browser and use the Jupyter notebooks. 

![containerrunning](https://github.com/dattalab/moseq2-app/blob/release/media/docker/containerrunning.jpg)
![containerruninggif](https://github.com/dattalab/moseq2-app/blob/release/media/docker/openbrowser.gif)

Input "moseq" as the password when Jupyter prompts you to input a password.

![jupyterpassword](https://github.com/dattalab/moseq2-app/blob/release/media/docker/jupyterpassword.jpg)

After inputting the password "moseq", you should see:
1. 4 MoSeq notebooks (files with the extension `.ipynb`) that were copied into your data folder
2. the contents of your local data folder. In the example shown below, the data folder contains 20 recording sessions from our [["small dataset" example|Download Test Data]].

![jupyterhome](https://github.com/dattalab/moseq2-app/blob/release/media/docker/jupyterhome.jpg)

Click on one of the notebooks to start running it and to try using MoSeq2 package suite!

## Step 8: [Optional] Use the command-line interface (CLI) from the container
The container includes the CLI in the MoSeq2 package suite if you also want to use the CLI tools. Open a Terminal and run the following command to start a `bash` shell from a running container:
```bash
docker exec -it <container name> /bin/bash
```
In our example, we named our container "moseq", so we run the following command to start a `bash` shell:
```bash
docker exec -it moseq /bin/bash
```

![cliterminal](https://github.com/dattalab/moseq2-app/blob/release/media/docker/cliterminal.jpg)
Alternatively, you can hover over the running container and click the `CLI` button to open a `sh` shell.

![cli](https://github.com/dattalab/moseq2-app/blob/release/media/docker/cli_button.jpg)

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

![dockerstop](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerstop.jpg)

You can restart the container and pick up where you left off by clicking the START button.
<!---dockerstart-->
![dockerstart](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerstart.jpg)

## Removing containers and images
You can see all the running containers and images on Docker Dashboard.

![Docker Dashboard Drop down](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerdashboard.jpg)

If you need to delete your containers, go to the `Containers/Apps` tab and click the trash can to delete the container.
<!---delete-->
![delete](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerdelete.jpg)

You can pull the latest version of the MoSeq container image or delete the image in the following window.
![Docker Image Overview](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerimagelist.jpg)

## Try out MoSeq with some test data
Now you should have MoSeq installed in your environment. If you want to explore MoSeq functionalities, check out the guide for [[downloading test data|Download Test Data]]. 
