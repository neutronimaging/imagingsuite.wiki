Several tools for image manipulation are implemented, they can be accessed from the menu in the main window by clicking on _File processing_. These tools are independent from eventually loaded data and processing chain in the main window.

[[figures/kiptoolScreenShots/FileProcessingMenu.png]]

The following tools are available:
* [Reslice Images](#resliceimages)
* [Merge Volumes](#mergevolumes)
* [File Conversion](#fileconversion)

## Reslice Images

With this dialog it is possible to reslice a 3D dataset along the other two orthogonal directions. Data are directly streamed to disk to the given destination path.
Steps:
1. browse to the input files
2. adjust if needed the first and last image indexes
3. click Preview to visualize a middle slice of the input dataset
4. select the desired orthogonal plane: XZ, YZ, or both
5. select the destination path
6. Click on start reslicing to run the module

[[figures/kiptoolScreenShots/ReslicerDialog.png]]

## Merge Volumes

[[figures/kiptoolScreenShots/MergeVolumes.png]]

## File Conversion

[[figures/kiptoolScreenShots/FileConversion.png]]

[[figures/kiptoolScreenShots/CombineScans.png]]

[[figures/kiptoolScreenShots/CombineRepeatedProjections.png]]

[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-KipTool)