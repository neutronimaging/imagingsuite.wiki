# ClassificationModules

The _ClassificationModules_ implement basic operation for image segmentation. From the Image processing tab click the _Add_ button and select the _ClassificationModules_ libraries, the following modules are available:
* [BasicThreshold](#basicthreshold)
* [DoubleThreshold](#doublethreshold)

# BasicThreshold:

creates a binary image with white value where pixels are above a user defined threshold value.
From the module dialog, the choice of the manual threshold is guided by displaying this value (green line) on top of image histogram. In the image panels, the original and processed images are shown.

[[figures/kiptoolScreenShots/BasicThreshold.png]]
[Go back up](#classificationmodules)

# DoubleThreshold

applies the region growing algorithm, starting from a small presegmented region (defined where image . higher threshold) bounded by a larger region (where image < lower threshold).

[[figures/kiptoolScreenShots/DoubleThreshold.png]]

[Go back up](#classificationmodules)

[Return to Image Processing modules](https://github.com/neutronimaging/imagingsuite/wiki/KipTool-manual:-Image-processing)

[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-KipTool)