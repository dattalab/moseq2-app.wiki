### Software Download Link
The Kinect Azure comes with its own SDK created by Microsoft. We recommend downloading the binary version `v1.4.1` of the Azure Kinect SDK found [on GitHub](https://github.com/microsoft/Azure-Kinect-Sensor-SDK/blob/develop/docs/usage.md). 

### Firmware Install
You will also need to install the Azure firmware upon connecting the camera to the computer. Windows will automatically prompt you to download and install the firmware once the camera connection is detected.

#### Ubuntu Install
Another means to install the Azure Kinect SDK is on a Ubuntu 18.04 Linux system. This installation method is for users who plan on recording data using the Windows Subsystem for Linux (WSL). To install it, simply run the following command:
```sudo apt install k4a-tools```

(For information on how to enable the WSL Ubuntu system, [click here](https://docs.microsoft.com/en-us/windows/wsl/install-win10) and unofficial instructions [here](https://winaero.com/blog/enable-wsl-windows-10-fall-creators-update/)

## Installed Tools
The installed SDK will include the following contents that you will use to test recording environments and acquire depth videos for MoSeq:
- The Azure Kinect Viewer: Use this tool to ensure your bucket is ready for MoSeq recordings.
- The Azure Kinect Recorder: Use this tool to record your MoSeq sessions.
