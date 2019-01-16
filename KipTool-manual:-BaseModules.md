The BaseModules implements basic image operation on a the pixel intensities. From the add button, select the _BaseModules_ library and choose between the available modules:

* [DoseCorrection](#dosecorrection)
* [ScaleData](#scaledata)
* [ClampData](#clampdata)

DoseCorrection
implements dose correction by normalizing images by the mean value of a user selected open beam region of interest (ROI) of the image itself;

ScaleData
saturates image intensity values below and above user defined gray values limits;

ClampData
scales linearly each pixel intensities according to an inter- cept and slope value given as inputs.

[Return to Image Processing Modules](https://github.com/neutronimaging/imagingsuite/wiki/KipTool-manual:-Image-processing)

[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-KipTool)