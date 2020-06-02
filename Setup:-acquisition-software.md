1. Download the latest release of [kinect2-nidaq](https://github.com/dattalab/kinect2-nidaq/releases).  Unzip the contents onto your desktop.  
1. Download and install the [Kinect for Windows Runtime 2.0](https://www.microsoft.com/en-us/download/details.aspx?id=44559)
1. Download and install the [Kinect for Windows SDK 2.0](https://www.microsoft.com/en-us/download/details.aspx?id=44561)
1. Even if you will not be using a National Instruments device, install the latest version of [NI-DAQmx](http://sine.ni.com/nips/cds/view/p/lang/en/nid/10181).  Click on **Download the Latest Version of NI-DAQmx**, then download the latest version for Windows.  Note that you will need to make a National Instruments account for the download.  **During the installation be sure to include support for the .NET Framework 4.0, 4.5, and 4.5.1 Languages Support**.  

The following images make the last step a little more clear, first select the directory for installing and proceed,

[[https://github.com/dattalab/moseq2-docs/blob/master/media/images/kinect2-nidaq/kinect2_nidaq_install_shot1.PNG]]

Be sure to choose a **custom** install,

[[https://github.com/dattalab/moseq2-docs/blob/master/media/images/kinect2-nidaq/kinect2_nidaq_install_shot2.PNG]]

Then choose to install the .NET support libraries to the local hard drive,

[[https://github.com/dattalab/moseq2-docs/blob/master/media/images/kinect2-nidaq/kinect2_nidaq_install_shot3.PNG]]
[[https://github.com/dattalab/moseq2-docs/blob/master/media/images/kinect2-nidaq/kinect2_nidaq_install_shot4.PNG]]

Finish the install.  Now try opening the `kinect2_nidaq.exe` / `kinect2_nidaq` file (depending on your version of Windows, the .exe extension may or may not be visible) in the folder you just unzipped onto your desktop.  After a few seconds you should see the following window,

[[https://github.com/dattalab/moseq2-docs/blob/master/media/images/kinect2-nidaq/kinect2_nidaq.PNG]]

Once everything is set up **be sure to collect a 30-45 minute test dataset**. Check the `depth_ts.txt` file to be sure that the dropped frame rate is less than 1%. If you look at the difference between neighboring timestamps, it should be ~30 (as in 30 milliseconds). 