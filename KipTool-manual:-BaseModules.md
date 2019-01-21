# BaseModules
The BaseModules implements basic image operation on a the pixel intensities. From the add button, select the _BaseModules_ library and choose between the available modules:

* [DoseCorrection](#dosecorrection)
* [ScaleData](#scaledata)
* [ClampData](#clampdata)

# DoseCorrection
Implements dose correction by normalizing images by the mean value of a user selected open beam region of interest (ROI) of the image itself.
Inputs are:
* selected ROI of an open beam region
* Slope and Intercecpt for linear scaling of pixel intensity

[[figures/kiptoolScreenShots/DoseCorrectionDlg.png]]

[Go back up](#basemodules)

# ScaleData
Scales linearly each pixel intensities according to an intercept and slope value given as inputs.
Inputs are:
* Slope and Intercept of the linear function used to scale each pixel intensity

[[figures/kiptoolScreenShots/ScaleDataDlg.png]]

[Go back up](#basemodules)

# ClampData
Saturates image intensity values below and above user defined grey values limits.
Inputs are:
* min and max pixel intensity values to applied for clamping

[[figures/kiptoolScreenShots/ClampDataDlg.png]]

[Go back up](#basemodules)

[Return to Image Processing Modules](https://github.com/neutronimaging/imagingsuite/wiki/KipTool-manual:-Image-processing)

[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-KipTool)