Follow this step-by-step guide to install and run MoSeq in a Docker container from a [Docker image](https://hub.docker.com/repository/docker/dattalab/moseq2). You can learn more about Docker images and containers in the [Docker Overview](https://docs.docker.com/get-started/overview/). 

To install the MoSeq2 package suite with Docker, you need to have Docker Desktop installed on your machine, create an account on [Docker Hub](https://hub.docker.com/) and sign in to Docker Desktop. Email your Docker Hub username to <dattalab@hms.harvard.edu> to get access to the MoSeq2 Docker image. 

At the end of this tutorial, you will have a MoSeq2 Docker image, from which you can run containers to use the MoSeq2 package suite.

## Step 1: Install and Launch Docker Desktop
Docker Desktop provides a GUI and other necessary functionalities to interact with Docker images and containers. You can launch Docker Desktop and go to the next step if it is already installed.

If you don't already have Docker Desktop installed on your machine, please follow the [official documentation](https://docs.docker.com/desktop/windows/install/) to install Docker Desktop with WSL2 backend. Reboot the computer as instructed.

After installing Docker, launch Docker Desktop. It takes a while for Docker to start, and you can tell that Docker is running when the bottom left turns green, as shown in the image below.
![Docker Dashboard](https://github.com/dattalab/moseq2-app/blob/release/media/dockerimg1.png)

## Step 2: Sign in to Docker Desktop
MoSeq2 Docker image is in a private repository so you will need to sign in to Docker Desktop to pull the image. Email <dattalab@hms.harvard.edu> to get access to the MoSeq image and sign in to Docker Desktop before running the following command if you haven't already done so.

Sign in to Docker Desktop as shown in the image below.
![docker sign in](https://github.com/dattalab/moseq2-app/blob/release/media/docker/docker_signin.png)

## Step 2: [Optional] Configure Docker Resource
<!---TODO: figure out minimum resource setting-->
Extraction and modeling steps in the MoSeq analysis pipeline could be resource-intensive. We recommend you configure the resources available to the container to maximize performance. This step is optional and you can go to the next step if you don't want to configure the resources.

Click on the setting button and then click on the "Resources" tab to configure Docker resources to achieve good MoSeq Performance.
![Docker Setting](https://github.com/dattalab/moseq2-app/blob/release/media/dockersetting.png)
We recommend the following resource setting:

![Docker Resource](https://github.com/dattalab/moseq2-app/blob/release/media/dockerresource.png)

## Step 3: Set Up Your Data Folder
The data folder is mounted to the Docker container that has the MoSeq2 package suite. It is the folder that has all the data and stores the results from the analysis pipeline. The data folder should be easy to find and contain all the data intended for MoSeq analysis.

For example, you can create a folder on your Desktop called `example_data` and store the data there.

## Step 4: Pull (download) the MoSeq2 Docker image from `dattalab` moseq2 repository
This is the actual step that pulls (downloads) the Docker image with the MoSeq2 package suite.

Click on the `Images` tab on the left, click on the `REMOTE REPOSITORIES` tab, and select `dattalab` from the dropdown menu.

![dockerremote](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerremote.png)

Hover over the latest MoSeq2 Docker image and click PULL to pull (download) the MoSeq2 Docker image from `dattalab` moseq2 repository.

![dockerremotepull](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerremoteimage.png)

## Step 5: Run the container from the MoSeq2 Docker image
The MoSeq2 package suite is used within a container run from the MoSeq2 Docker image and the container is the environment you interact with.

Click on the `LOCAL` tab and you should see the `dattalab/moseq2` image downloaded to your local environment. Hover over the Docker image and click RUN to start running a container from the image.

![dockerrunimage](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerrun.png)

A popup window will open after you click RUN and you MUST configure the container setting to use all the MoSeq2 package suite functionalities. 

- `Container Name` sets the name of the container. You can name the container with whatever name of your choice and in the example below, the name of the container is "moseq".

- `Local Host` in `Ports` adds the port Jupyter notebooks talk to. You can set it to whatever port that's not ins used and we recommend choosing "8888" or "12345". In the example below, we set it to be "12345".

- `Host Path` in `Volumes` mounts (connects) the data folder to the container. You can click the `...` in the text field to select the folder that contains your data. In the example below, the path points to `example_data` on the Desktop.

- `Container Path` in `Volumes` specify the folder in the container that the data folder connects to. You MOST set the path to be "\data" like the example below.


![dockercontainerconfig](https://github.com/dattalab/moseq2-app/blob/release/media/docker/containerrunsetting.png)

## Step 6: Open the Jupyter notebooks
This step opens a browser to interact with the Jupyter notebooks to use the MoSeq2 package suite on your data.

Click on the `Containers/Apps` tab and you should find the running container. Hover over the running container and click the `OPEN IN BROWSWER` button to open a browser for the Jupyter notebooks. 

![containerrunning](https://github.com/dattalab/moseq2-app/blob/release/media/docker/containerrunning.png)

Input "moseq" as the password when Jupyter prompts you to input a password.

![jupyterpassword](https://github.com/dattalab/moseq2-app/blob/release/media/docker/jupyterpassword.png)

After inputting the password "moseq", you should see your data and the MoSeq Jupyter Notebooks.

![jupyterhome](https://github.com/dattalab/moseq2-app/blob/release/media/docker/jupyterhome.png)

## Step 7: [Optional] Use the CLI in the container
The container includes the CLI in the MoSeq2 package suite if you want to use the CLI tools. Open a Command Prompt or a PowerShell and run the following command to start a `bash` shell from a running container:
```bash
docker exec -it <container name> /bin/bash
```
If you have named your container the same as the example, you can run the following command to start a `bash` shell:
```bash
docker exec -it moseq /bin/bash
```

![cliterminal](https://github.com/dattalab/moseq2-app/blob/release/media/docker/cliterminal.png)
Alternatively, you can hover over the running container and click the `CLI` button to open a `sh` shell.

![cli](https://github.com/dattalab/moseq2-app/blob/release/media/docker/cli_button.png)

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

## Step 8: Exit/stop the container
Exit/stop the container when you are done by clicking the STOP button.

![dockerstop](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerstop.png)

You can restart the container by clicking the START button.
<!---dockerstart-->
![dockerstart](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerstart.png)

## Step 9: Finishing Up and Cleaning Up the Containers and Images
You can see all the running containers and images on Docker Dashboard.

![Docker Dashboard Drop down](https://github.com/dattalab/moseq2-app/blob/release/media/dockerdashboard.png)


You can see all the containers in `Containers/Apps` tab and delete the container when you are done.
<!---delete-->
![delete](https://github.com/dattalab/moseq2-app/blob/release/media/docker/dockerdelete.png)

You can pull the latest version of the MoSeq container image or delete the image when you are done.
![Docker Image Overview](https://github.com/dattalab/moseq2-app/blob/release/media/dockerimagelist.png)

## Try out MoSeq with some test data
Now you should have MoSeq installed in your environment. If you want to explore MoSeq functionalities, check out the guide for [downloading test data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data). 
