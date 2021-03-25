After installing both the Azure Kinect Viewer and Recorder, use the Viewer tool to ensure that your bucket/arena is ready for data acquisition. To launch the tool, search for the k4aviewer.exe application in using the desktop search bar.

## Camera Placement
Ensure that the camera is placed directly in the middle of the bucket in order to accurately capture the depth values throughout the bucket. Additionally, the camera must be over around ~70cm above the bucket floor in order to properly capture all of the depth values throughout each recording.

![image](https://drive.google.com/uc?export=view&id=1BINUz6r-wJA98srnu6pvflXstXwqIx02)

## Azure Kinect Viewer
Select the detected device’s serial number to open and select the “Open Device” button. We recommend using the default acquisition parameters: 
- Near Field of View (NFOV) Unbinned
- 30 FPS

__Note: The color camera mode is unnecessary and is not used in the MoSeq analysis pipeline, so you can leave the `Enable Color Camera` box unchecked.__

![image](https://drive.google.com/uc?export=view&id=1sWL4KWUo2AjX6jGovko6MFHkpUfWgbMA)

Then, select the “Start” button to begin the preview session.

### 3D Point Cloud Viewer
The best way to determine whether an area is ready for MoSeq recordings is to use the 3D Point Cloud Visualization tool built into the Viewer tool. Toggle the View Mode to 3D to begin the 3D depth representation preview. A bucket is considered ready for MoSeq acquisition is when the entire bucket floor, and the lower ~9 inches of the bucket walls. The wall-floor junction is particularly important to look out of as that is where the rodent will present a lot of its time. 

Use the mouse to click and drag the point cloud to view different angles of the bucket walls to ensure there are no missing spots. If there are missing regions, refer to the Bucket Preparation section and sand the remaining bucket bucket regions appropriately.

Below is an example of a 3D point cloud visualization of a mouse inside an appropriately sanded bucket. __Notice how the height of the captured bucket walls exceeds that of the maximum mouse height__:
#### Good Example
![image](https://drive.google.com/uc?export=view&id=1h-dXlWEUSJEIIvYK95xuUckM523PJlq0)

The following gif is an example of what a poorly sanded bucket would look like in the 3D Point Cloud Viewer:
#### Bad Example
![image](https://drive.google.com/uc?export=view&id=1ZnM1TQ7iDqIaI3ztHYcbwyz4_nA7ELoZ)
***

## Azure Kinect Recorder
Once the bucket is ready for MoSeq recordings, launch the Ubuntu Terminal application to use the installed Azure Kinect Recorder tool CLI-based commands.

We recommend users create a new folder to contain each separate recording such that the data organization is compatible with MoSeq. The color mode is turned off to reduce file size, as RGB videos are not used. The depth mode is set to the default setting, NFOV_UNBINNED, in order to best capture the rodent and full arena. The rate is set to 30 FPS, and the recording length is set to 2700 seconds, equal to 45 minutes of recording time. 

#### CLI Command Example
To record a 45 minute depth video best compatible with MoSeq, use the following command template:
```
mkdir session_xxx/
k4arecorder --imu OFF -c OFF -d NFOV_UNBINNED -r 30 -l 2700 session_xxx/depth.mkv
```