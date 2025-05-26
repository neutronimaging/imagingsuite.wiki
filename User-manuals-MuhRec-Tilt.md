[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-MuhRec)

# Tilt correction
When the turn table and detector are not aligned there will be an error in the
reconstructed data. For small deviations this error can be corrected by
adjusting the center of rotation for each slice. In MuhRec you have two
parameters for the tilt correction. The first is the axis tilt angle and the
other set the pivot point relative to the image.


The pivot is used for long samples where the turn table is located far away from
the detector. For a single data set this parameter is less important than when
you have several scans that you want to merge after the completed
reconstruction. It is not possible to correct for both detector and pivot tilt
simultaneously in the current version. The figure below shows the two
different detector rotations.

[[figures/axis_tilt.png]]

Possible acquisition axis tilts.

[[figures/tilt_sample.png]]

## How MuhRec corrects for tilts

The tilt correction in Muhrec is only intended for small angles (<0.5deg) assuming the experiment setup is well aligned.
It uses a simplified correction to speed up the processing. The correction moves the center of rotation from slice to slice to the position computed from the tilt angle. The correct method would be rotating the projection, but this requires more data and also longer processing times. 

It is recommended to apply rotations greater than 0.5deg before loading the projections in MuhRec because the implemented correction will cause imprecise reconstruction above this limit. 

The plot below shows how many lines away from the correct position the projection data is fetched. This should ideally be less than one line. Up to 2.5 lines is acceptable, but beyond that there will be considerable distortions of the reconstructed image. This is in particular visible with fine details in the perimeter of the object. The greatest correction angle of course depends on the object radius.  Compact objects near the center of rotation are less affected than wide objects or objects far from the center.

Initially, the approximation appears as blur. Greater corrections can cause severe distortions in the reconstructed image.

![tilt_angles](https://github.com/user-attachments/assets/dc29e433-5198-4011-95e6-41329378d4ea)



[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-MuhRec)