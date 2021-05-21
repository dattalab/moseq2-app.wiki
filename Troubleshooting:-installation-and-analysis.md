## Installation

**I: Installation process is stalling when running `./scripts/install_moseq2_app.sh`.**  
*S: If GitHub is stalling when trying to clone MoSeq repos, run `git pull` prior to the install command.*

***

**Q: I am experiencing a GCC related error while running the `./scripts/install_moseq2_app.sh` command. What do I do?**
*A: First, make sure you have a compatible version of GCC installed. You can do this by running the following command(s):*
```
# below commands output a path similars to: /usr/local/bin/gcc-7
which gcc-7 
which g++-7
```

If either of the paths are not showing up, follow the following instructions:

For Mac users:
```
# install homebrew if it is not already installed
brew install gcc@7
```

For Linux users:
```
sudo apt-get install -y software-properties-common
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt update
sudo apt install g++-7 -y
```

Next, create environmental variables to indicate to MoSeq explicitly which gcc versions to use:
```
export CC="$(which gcc-7)"
export CXX="$(which g++-7)"
```

Finally, run the installation script again: `./scripts/install_moseq2_app.sh`

***

**Q: While trying to install moseq2-model I get an error about no option `--process-dependency-links`, what's the deal?**   
*A: We're aware of this issue, pip version 19 broke dependency links, and we've issued a patch to fix this. In the meantime you can simply downgrade pip by issues, `pip install "pip<19"` and trying to reinstall moseq2-model with `--process-dependency-links`.* 

<br><br>
Additional troubleshooting information can be found in the [Jupyter Notebook](https://github.com/dattalab/moseq2-app/blob/release/MoSeq2-Notebook.ipynb).


**Q: Why do I get an OpenMP error when trying to install MoSeq2-model on a Mac?**  
*A: This is an issue with the Mac supplied version of gcc.  Install the latest gcc using [homebrew](https://brew.sh/) then set your gcc and gxx to use the homebrew version.* . Note that this command is relevant for gcc-7, this may change at any point to, e.g. gcc-8. Run `ls /usr/local/bin/gcc*` to determine the gcc version you have.

```bash
# to install gcc, run the following:
brew install gcc
export CC=/usr/local/bin/gcc-7 # if you have version 7
export CXX=/usr/local/bin/g++-7 # if you have version 7
```

If you installed `moseq2-model` via `git clone https://github.com/dattalab/moseq2-model.git`, run the following:
```bash
# navigate to where you downloaded the MoSeq repositories, i.e.,
cd ~/python_repos/moseq2-model/
# install the current directory, same as `pip install -e $PWD`
pip install -e .
```

If you installed it via `pip install git+https://github.com/dattalab/moseq2-model.git` then try re-installing with the same command.

***

**Q: I am STILL seeing compilation errors for installing MoSeq2-model on a Mac (esp. OS X Mojave)?**  
*A: Follow the instructions [here](https://stackoverflow.com/questions/52509602/cant-compile-c-program-on-a-mac-after-upgrade-to-mojave), in particular you'll need to reinstall the macOS SDK headers using `open /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg` after installing the latest version of xcode.*


***

**Q: Why I do get an error about logsumexp not being imported correctly when running moseq2-model?**  
*A: SciPy changed the import path for the function `logsumexp` in v1.0.  You can install the latest version before 1.0 via `pip install scipy<1.0` (pass the force option if necessary).*


***
***

## Analysis

**Q: My session was flagged as corrupted, what do I do next?**  
<img src="https://drive.google.com/uc?export=view&id=12g7AIq5jD0QdWE8_7jVTewlS9Q1fIrsb">  
*A: Check the position heatmap for that session to check if the ROI was captured correctly. An example of the kind of irregularity that could cause a session to be flagged is shown below:*  
<img src="https://drive.google.com/uc?export=view&id=1EtM_DzOj4DOc6JzfqRHaM3koaIswMkre">  
Once you have identified the outlier session, you can choose to diagnose the ROI using the interactive ROI tool, and update the extraction parameters to properly re-extract the session. If that fails again, then you may need to discard the corrupted session.

***

**Q: My ROI is not being detected at all, what parameters do I change to fix this?**   
*A: Edit the following configuration parameters to control how the ROI is being computed:*
 - Set the `camera_type` to `'manual'`.
 - Increase the `noise_tolerance` in order for more depth values to be counted in the depth range (included in the ROI).
 - Edit the `bg_roi_weights` to accept larger depth value regions. The `bg_roi_weights` parameters is a 3-tuple describing `(area, extent, dist)`.
    - Increase the `area` value to be less restrictive.
    - Set the `dist` value to equal the number of corners (1 for circular arenas), and
    - Scan the extent values `[0.1, 1, 2, 4, 10]`, sticking with the value that yields the best ROI.  
- To edit the parameters in the Jupyter Notebook, use the following example template (as seen in the Interactive ROI Tool Cell):
`config_data['camera_type'] = 'manual'`
`config_data['noise_tolerance'] = 100`
`config_data['bg_roi_weights'] = (1, .1, 1)`
- To edit the parameters using the CLI, using the parameter flags `--camera-type manual`, etc.

***

**Q: My crowd movies are empty and the movies are 0 bytes in size but I don't see any errors, why?**  
*A: You likely are using the wrong version of ffmpeg, or don't have the proper movie encoders. Make sure you download ffmpeg 
like so: `conda install -c conda-forge ffmpeg`.*

***

**Q: How do I load the raw data in Python or MATLAB?**  
*A: The depth frames are saved as binary data in 16-bit little Endian format.  See [this function](https://github.com/dattalab/moseq2-extract/blob/master/moseq2_extract/io/video.py#L33) to load in raw data in Python. In MATLAB use the following code:*

```MATLAB
width=512;
height=424;
start_point=1; % start frame
frames_to_read=100; % frames to read

fid=fopen(PATH_TO_DATA, 'rb');

bytes_per_frame = height * width * 2; %2 bytes per int16
offset = bytes_per_frame * (start_point - 1);
fseek(fid, offset, 'bof'); % seek to the correct point

% note that width and height are permuted here
raw_frames = reshape(fread(fid, (width * height) * frames_to_read, '*int16'), [width height frames_to_read]);
```

***

**Q: The ROI detection isn't working, how do I fix this?**  
*A: First, make sure that the floor of the arena is between the bounds set by `--bg-roi-depth-range` in `moseq2-extract find-roi` or `moseq2-extract extract`.  If that doesn't work you will likely need to tweak `--bg-roi-weights`, which set weights for the area, extent, and distance from center for the ROI, e.g. if you only want the largest ROI by area, set to `--bg-roi-weights 1 0 0`, which excludes extent and distance altogether.  The ROI detector finds all planes within the specified depth range and ranks them according to their area (higher weight favors larger area), extent (using the OpenCV contour definition, higher weight favors larger extent), and distance from center (higher weight favors closeness to the center).  Note that only the relative magnitudes are used, the absolute mangitudes of the weights do not matter. If you find it hard to exclude walls, also turn on the gradient filter with `--bg-roi-gradient-filter True`.*


***


