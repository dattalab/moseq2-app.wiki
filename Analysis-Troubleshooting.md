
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


