

This step-by-step guide walks you through installing MoSeq using a [Docker container image](https://hub.docker.com/repository/docker/verseysherry/moseq2). You can learn more about Docker and containers in the [Docker Overview](https://docs.docker.com/get-started/overview/). To install MoSeq, you need to have Docker Desktop installed on your machine.
 <!---Video tutorials here-->

## Step 1: Install and Launch Docker
If you don't already have Docker Desktop installed on your machine, please follow the [official documentation](https://docs.docker.com/desktop/windows/install/) to install Docker Desktop with WSL2 backend. Reboot the computer as instructed.

After installing Docker, launch Docker Desktop. It takes a while for Docker to start, and you can tell that Docker is running when the bottom left turns green, as shown in the image below.
![Docker Dashboard](https://github.com/dattalab/moseq2-app/blob/release/media/dockerimg1.png)

## Step 2: Configure Docker Resource
Click on setting button and then click on the "Resources" tab to configure Docker resources to achieve good MoSeq Performance.
![Docker Setting](https://github.com/dattalab/moseq2-app/blob/release/media/dockersetting.png)
We recommend the following resources setting:
![Docker Resource](https://github.com/dattalab/moseq2-app/blob/release/media/dockerresource.png)

## Step 3: Set Up Your Data Folder
The data folder is the folder that get connected to the Docker container that runs MoSeq. This folder can be any folder on your machine that's easy to find for you, and the data to run MoSeq on should live there.

For example, you can create folder on your Desktop called `example_data` and store the data there.

**Step 4 - 6 are in CMD**

## Step 4: Download the MoSeq Container Image to Install MoSeq and Launch the Container
In your Start menu, search for `cmd` to launch CMD, the Windows default command line interpreter.
Navigate to the directory that your data lives using `cd`. When you are in the right directory, you should see your data in the directory when you run `dir`. The absolute path to your data folder is on the left side of the prompt.

To download the MoSeq Container Image and connect your data folder to the container, run
<!---need to change to latest version everytime-->
```bash
docker run -ti -p 8888:8888 -v <data folder path>:/root/data verseysherry/moseq2:latest
```
**Notes:** For data folder path, please use `\\` instead of `\ `. For example, if your data folder is called `example_data`, and it lives on your Desktop, the command may look like
```bash
# download and launch container
docker run -ti -p 8888:8888 -v C:\\Users\\<username>\\Desktop\\example_data:/root/data verseysherry/moseq2:latest
```
Notes: This command wil automatically download the container image if it is not already downloaded and **this is the same command to launch the container for future usage**.
Once the container is launched, you can run the following code block to verify the versions of MoSeq related packages. To check the versions of all the related packages, run
```bash
moseq2-extract --version
moseq2-pca --version
moseq2-model --version
moseq2-viz --version
```
The version number should be:
```bash
moseq2-extract==
moseq2-pca==
moseq2-model==
moseq2-viz==
```

At this stage, you are ready to use our Command Line Interface (CLI) MoSeq tools. You can see instructions for the tools by running:
```bash
moseq2-extract --help
moseq2-pca --help
moseq2-model --help
moseq2-viz --help
```

## Step 5: Run Jupyter Notebooks
The container comes with a series of Jupyter notebooks for your to use MoSeq. To use the Jupyter notebooks, run
```bash
# copy the notebooks to your data folder
cp *ipynb ./data
# navigate to data folder
cd data
# start Jupyter Notebook server
jupyter notebook --port=8888 --ip=0.0.0.0 --no-browser --allow-root
```
Copy the bottom URL to your browser, and you should see the data and the Jupyter notebooks.
![Docker Jupyter notebook](https://github.com/dattalab/moseq2-app/blob/release/media/dockernotebook.png)

**Notes:** Please ensure there are no other instances of Jupyter server running when you use the Jupyter notebooks in the container. The container uses port 8888 and that may clash with the existing Jupyter server instance. Alternatively, you can change `docker run -ti -p <some port that's not in use>:8888 -v <data folder path>:/root/data verseysherry/moseq2:latest`

To terminate the Jupyter server, press [control] +C.

## Step 6: Exiting the container
To exit the container after you are done with CLI and/or terminated the Jupyter server, run
```bash
exit
```

## Step 7: Finishing Up and Cleaning Up the Containers and Images
You can see all the running containers and container images in Docker Desktop Dashboard.

![Docker Dashboard Drop down](https://github.com/dattalab/moseq2-app/blob/release/media/dockerdashboard.png)


You can delete the container when you are done.
![Docker Container Overview](https://github.com/dattalab/moseq2-app/blob/release/media/dockercontainerlist.png)

You can pull the latest version of the MoSeq container image or delete the image when you are done.
![Docker Image Overview](https://github.com/dattalab/moseq2-app/blob/release/media/dockerimagelist.png)

## Try Our Test Data
Now you should have MoSeq installed in your environment. If you want to explore MoSeq functionalities, check out our [test data](https://github.com/dattalab/moseq2-app/wiki/Download-Test-Data). 
