# Experiment descriptions

[How to perform a CT experiment](CTExperimentDescription)
## The Contrast sample
The contrast sample from the previous iteration of the project (Kaestner, et al., 2013) has been updated by replacing the PE inset with an inset of Ti. This was done to reduce the effect of starvation streaks that appears in particular for combinations of the high attenuation insets. The contrast sample is intended verify the ability to quantitatively determine the attenuation coefficients for five materials using computed tomography.
The experiment requires the acquisition of a CT projection data set and the following reconstruction to provide the data required for the analysis. <br/>
<img width="200" alt="Contrast sample" src="https://github.com/neutronimaging/imagingsuite/wiki/figures/niqaSamples/IMG_0039.jpg" class="center">

Experiment workflow
1.	Place the contrast test object on the sample table. Best results are obtained if the object is placed eccentric to the acquisition axis. The reason is that ring cleaning algorithms are sensitive to round shapes and would try to correct the sample edges.
2.	Perform the CT scan as described in [How to perform a CT experiment](CTExperimentDescription).
3.	Reconstruct the projection data to a volume data set. Make a note of which attenuation coefficient interval was used for the mapping to 16-bit unsigned data format.