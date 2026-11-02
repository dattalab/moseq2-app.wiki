### Step 1

Set up all your brackets with nuts and bolts like this: 

![](https://github.com/dattalab/moseq2-docs/blob/master/media/videos/cage/bracket_prep.gif)

Note: the orientation of the nut is crucial! Please be sure the lip of the nut is facing exactly as is shown:

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/nut_orientation.jpg)

### Step 2

Make 4 right angles with one short 19.5" (49.5cm) beam and one long beam, like this:

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/right_angle.JPG)

Note: The best way to secure the corner bracket to the 80/20 is by sliding it in like this: 

![](https://github.com/dattalab/moseq2-docs/blob/master/media/videos/cage/beam_to_bracket.gif)

Note: Orientation of the nut when sliding the bracket into the 80/20:

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/nut_orientation_2.jpg)

### Step 3: The Bottom
After four independent right angles are made, it's time to join them.  Attach a second bracket to your long beams like this, making sure to have the beam and empty bracket in the same location on each corner:

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/base_bracket_position.JPG)

Then, make the bottom:

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/bottom_full.JPG)

### Step 4: The Top
Now assemble the top portion of the cage, which will slide right into the bottom portion from Step 3 and eventually hold the Kinect.

First, make two of these with 19.5" (49.5cm) beams:

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/top_bracket_beams.JPG)

Then, slide four inside corner brackets into those beams (these tighten with a 1/8" hex wrench):

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/inside_corner_bracket_install.JPG)

Next, assemble the tube bracket -- this will hold a tube that the Kinect will be secured to. Slide two nuts (80/20 part #3202) into an 18.5" (47cm) 80/20 beam, then secure the bracket to the beam with two 1/4-20 × 0.875" screws (80/20 part #3068). A 0.75" screw only reaches about two threads into the nut here:

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/tube_holder.jpg)

Finally, assemble the top...ON THE FLOOR!  You will be sliding the inside corner brackets around in multiple directions; floor assembly makes things much easier:

__NOTE: Make sure to adjust the inside-corner brackets to leave a 0.5" gap on both sides of the 18.5" (47cm) bars.__ The top will not fit on the rig otherwise.

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/top_full.JPG)

### Step 5: Top + Bottom
After securing bolts so that no beams are sliding around, slide the top into the bottom (now a good time to phone a friend for assistance):

![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/top_plus_bottom.JPG)
# [CRITICAL] Note: The recommended height for Kinect video acquisition is 26.5" (67.3cm) from the Kinect sensor to the bottom of the apparatus.  

Attach the tube to another tube bracket:
![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/tube_bracket.jpg)

Now, connect the Kinect with a single 1/4-20 screw:
![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/attach_kinect.jpg)

Done!
![](https://github.com/dattalab/moseq2-docs/blob/master/media/images/cage/done.JPG)

***
It is critical that the Kinect2 depth camera is 67.3 ± 0.5 cm to the bucket floor to ensure the acquisition quality. The mouse would be too small when the depth camera is too high and part of the mouse will be cropped out because the part exceeds the minimum depth threshold of the camera.

You can verify the camera height after installing [the acquisition software](https://github.com/dattalab/kinect2-nidaq/wiki).
<!---todo: steps to check camera height using the preview in the acquisition software-->
<!---todo: steps to record a sample depth video and run extraction-->