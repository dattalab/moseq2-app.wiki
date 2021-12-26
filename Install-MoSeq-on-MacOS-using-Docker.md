Follow this step-by-step guide to install MoSeq via a [Docker Image](https://hub.docker.com/repository/docker/dattalab/moseq2). You can learn more about Docker and containers in the [Docker Overview](https://docs.docker.com/get-started/overview/). 

To install the MoSeq2 package suite with Docker, you need to have Docker Desktop installed on your machine, create an account on [Docker Hub](https://hub.docker.com/) and sign in to Docker Desktop. Email your Docker Hub username to <dattalab@hms.harvard.edu> to get access to the MoSeq2 Docker container image. 

At the end of this tutorial, you will have a working version of the MoSeq2 package suite running in a Docker container.

## Step 1: Install and Launch Docker Desktop
Docker Desktop provides a GUI and other necessary functionalities to interact with Docker images and containers. You can launch Docker Desktop and go to the next step if it is already installed. 

If you don't already have Docker Desktop installed on your machine, please follow the [official documentation](https://docs.docker.com/get-started/) to install Docker Desktop. 

After installing Docker, launch Docker Desktop. It takes a while for it to start, and you can tell that Docker is running when the bottom left turns green, as shown in the image below.
![Docker Dashboard](https://github.com/dattalab/moseq2-app/blob/release/media/dockerimg1.png)

## Step 2: Configure Docker Resource
<!---TODO: figure out minimum resource setting-->
Extraction and modeling steps in the MoSeq analysis pipeline could be resource-intensive. We recommend you configure the resources available to the container to maximize performance. This step is optional and you can go to the next step if you don't want to configure the resources.

Click on the setting button and then click on the "Resources" tab to configure Docker resources to achieve good MoSeq Performance.
![Docker Setting](https://github.com/dattalab/moseq2-app/blob/release/media/dockersetting.png)
We recommend the following resource setting:

![Docker Resource](https://github.com/dattalab/moseq2-app/blob/release/media/dockerresource.png)

## Step 3: Set Up Your Data Folder
The data folder is mounted to the Docker container that has the MoSeq2 package suite. It is the folder that has all the data and stores the results from the analysis pipeline. The data folder should be easy to find and contain all the data intended for MoSeq analysis.

For example, you can create a folder on your Desktop called `example_data` and store the data there.

## Step 4: Open your Terminal application
**Step 5 - 7 take place within your terminal**
MacOS comes with the Terminal app and you can find it by searching for "Terminal" in the search box in your Launchpad. If you can't figure out how to open up Terminal, you can check out [this documentation](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac) or a quick Google search will have the information you're looking for.

## Step 5: Pull (download) the MoSeq2 Docker image and Launch the Container
This is the actual step that pulls (downloads) the Docker image with the MoSeq2 package suite and launches the container. If the image has not been downloaded, the command will download the image and launch the container. Otherwise, the command will launch the container.

In your terminal, navigate to the directory that has your data folder using `cd`. When you are in the right directory, you should see your data folder in the directory when you run `ls`. If your data folder name is `example_data`, when you run `ls` in the right directory, you should see `example_data`.

Email <dattalab@hms.harvard.edu> to get access to the MoSeq Docker container image and sign in to Docker Desktop before running the following command if you haven't already done so.

To download the doker image, and/or launch the container, and mount your data folder to the container, run
<!---need to change to latest version everytime-->
```bash
docker run -ti -p 8888:8888 -v $(pwd)/example_data:/root/data dattalab/moseq2:v1.0.2beta
```
Alternatively, if you know the absolute path to your data folder. you can run:
```bash
docker run -ti -p 8888:8888 -v <data folder path>:/root/data dattalab/moseq2:v1.0.2beta
```
If your data folder is called `example_data`, and it lives on your Desktop, run the 
```bash
# navigate to the directory that has the data folder
cd Desktop
# download and launch container
docker run -ti -p 8888:8888 -v $(pwd)/example_data:/root/data dattalab/moseq2:v1.0.2beta
```
This command will automatically download the container image if it is not already downloaded and **this is the same command to launch the container for future usage**.

Once the container is launched, you can verify that all the MoSeq2 related packages are in the container by checking the version number of each package. You can print the version number of each package by running the following commands:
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

At this stage, you are ready to use our Command Line Interface (CLI) in the MoSeq package suite. You can find the instructions by running:
```bash
moseq2-extract --help
moseq2-pca --help
moseq2-model --help
moseq2-viz --help
```

## Step 6: Run Jupyter Notebooks
The MoSeq2 package suite comes with a series of Jupyter notebooks for the MoSeq analysis pipeline. You can use the notebooks to run the MoSeq analysis pipeline that includes extraction, PCA, modeling, analysis, and visualization.

To use the Jupyter notebooks, run
```bash
# copy the notebooks to your data folder
cp *ipynb ./data
# navigate to the data folder
cd data
# start Jupyter Notebook server
jupyter notebook --port=8888 --ip=0.0.0.0 --no-browser --allow-root
```
Copy the bottom URL to your browser, and you should see the data and the Jupyter notebooks.
![Docker Jupyter notebook](https://github.com/dattalab/moseq2-app/blob/release/media/dockernotebook.png)

**Notes:** Please ensure there are no other instances of the Jupyter server running when you use the Jupyter notebooks in the container. The container uses port 8888 and that may clash with the existing Jupyter server instance. Alternatively, you can change `docker run -ti -p <some port that's not in use>:8888 -v <data folder path>:/root/data dattalab/moseq2:v1.0.2beta`. eg. `docker run -ti -p 8889:8888 -v <data folder path>:/root/data dattalab/moseq2:v1.0.2beta`

Use the same command as above to navigate the data folder. After copying the bottom URL to the browser, change the `http://127.0.0.1:8888/?token=xxxxx` to `http://127.0.0.1:<some port that's not in use>/?token=xxxxx`. eg. `http://127.0.0.1:8889/?token=xxxxx`.

To terminate the Jupyter server, press [control] +C.

## Step 7: Exiting the container
To exit the container after you are done with CLI and/or terminated the Jupyter server, run
```bash
exit
```

## Step 8: Finishing Up and Cleaning Up the Containers and Images
You can see all the running containers and container images in Docker Desktop Dashboard.

![Docker Dashboard Drop down](https://github.com/dattalab/moseq2-app/blob/release/media/dockerdashboard.png)


You can delete the container when you are done.
![Docker Container Overview](https://github.com/dattalab/moseq2-app/blob/release/media/dockercontainerlist.png)

You can pull the latest version of the MoSeq container image or delete the image when you are done.
![Docker Image Overview](https://github.com/dattalab/moseq2-app/blob/release/media/dockerimagelist.png)

## Try out MoSeq with some test data
Now you should have MoSeq installed in your environment. If you want to explore MoSeq functionalities, check out the guide for [downloading test data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data). 
