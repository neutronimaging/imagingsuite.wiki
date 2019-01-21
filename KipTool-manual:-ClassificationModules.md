# ClassificationModules

The ClassificationModules implement basic operation for image segmentation. From the Image processing tab click the Add button and select the ClassificationModules libraries, the following modules are available:
* [BasicThreshold](#basicthreshold)
* [DoubleThreshold](#doublethreshold)

# BasicThreshold:

creates a binary image with white value where pixels are above a user defined threshold value.

[Go back up](#classificationmodules)

# DoubleThreshold

applies the region growing algorithm, starting from a small presegmented region (defined where image \textgreater higher threshold) bounded by a larger region (where image \textgreater lower threshold).

[Go back up](#classificationmodules)

[Return to Image Processing modules](https://github.com/neutronimaging/imagingsuite/wiki/KipTool-manual:-Image-processing)

[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-KipTool)