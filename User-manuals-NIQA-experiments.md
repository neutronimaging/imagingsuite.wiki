## How to perform CT experiments
### Acquisition
The experiment procedure to acquire CT projections is as follows:
0.	Preparations: Install camera, scintillator, set needed field of view, focus.
1.	Place the sample as close to the detector as possible.
2.	Assure that the sample is inside the field of view in all rotational directions. Typical test procedure: turn the sample in the intended arc 0 to 180 or 360 in steps of 45 or 90 degrees. Here, you can use short exposure times as we are only interested in visually observe the position.
3.	Provide the same open beam area outside the sample in each projection. This can be used for normalization of beam intensity.
4.	Choose if you want a half turn scan or a full turn scan.
5.	Select number of projections. The Nyquist theorem requires 1.5 times the sample width in pixels, but acceptable results can still be obtained 0.5 times the sample width. The cost of taking less projections is that you may start seeing aliasing artifacts in regions far away from the center of rotation. 
6.	Remove the sample from FOV. The best way to remove the sample is to use the linear stages in your sample environment. 
7.	Choose your exposure time, and avoid oversaturation of any pixel. The signal-to-noise ratio depends on the dose, i.e. longer exposures will increase the signal-to-noise ratio. Acquire between 5 and 10 flat field images (open beam). The number of projections also plays a role here - more is better.
8.	Close the neutron shutters and acquire 5-10 dark current images. 
9.	Bring the sample back into the FOV and start the CT acquisition.

### CT reconstruction
The acquired data needs to be reconstructed using a CT reconstruction software. The workflow for reconstruction may vary between different software. But in general, the following steps are required:
1.	Normalization of the projection data (possibly sinogram generation).
2.	Find center of rotation. There may be guides for this in the tools.
3.	Find tilt angle of the acquisition axis. This is important as even a fraction of a degree may have great impact of the reconstructed quality. As a rule of thumb: tilt angle should less than 0.3 deg. This is a parameter that should be minimized during acquisition.
4.	Artifact reduction. The typical artifacts are rings and lines, removing them will have a great impact in the image quality. Cleaning is easier if you have high SNR images.
5.	Start reconstruction of the entire volume.
