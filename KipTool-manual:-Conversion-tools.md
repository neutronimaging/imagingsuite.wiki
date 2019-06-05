Several tools for image manipulation are implemented, they can be accessed from the menu in the main window by clicking on _File processing_. These tools are independent from eventually loaded data and processing chain in the main window.

[[figures/kiptoolScreenShots/FileProcessingMenu.png]]

The following tools are available:
* [Reslice Images](#resliceimages)
* [Merge Volumes](#mergevolumes)
* [File Conversion](#fileconversion)

## Reslice Images

With this dialog it is possible to reslice a 3D dataset along the other two orthogonal directions. Data are directly streamed to disk to the given destination path.

Steps:
1. Browse to the input files.
2. Adjust if needed the first and last image indexes.
3. Click _Preview_ to visualize a middle slice of the input dataset.
4. Select the desired orthogonal plane: XZ, YZ, or both.
5. Select the _Destination path_
6. Click on _Start reslicing_ to run the module.

[[figures/kiptoolScreenShots/ReslicerDialog.png]]

## Merge Volumes

This module implements the stitching of registered datasets. The module requires that the two volumes have a common overlapping region that will be averaged. After that, a new merged volume will be created and saved.

Steps:
1. In the _Input data_ area, browse to the input data paths.

[[figures/kiptoolScreenShots/MergeVolumes.png]]

## File Conversion

[[figures/kiptoolScreenShots/FileConversion.png]]

[[figures/kiptoolScreenShots/CombineScans.png]]

[[figures/kiptoolScreenShots/CombineRepeatedProjections.png]]

[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-KipTool)