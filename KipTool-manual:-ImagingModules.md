# ImagingModules

The ImagingModules library implements the most used image denoising algorithms. From the Image processing tab click the _Add_ button and select the _libImagingModules_ libraries, the following modules are available:
* [BBLogNorm](#bblognorm)
* [MorphSpotCleaning](#morphspotcleaning)
* [StripeFilter](#stripefilter)

# BBLogNorm 
Implements the image referencing with the black body approach: reference normalization with scattering and systematic bias correction by processing dedicated images obtained with interposed grid of "blak bodies", i.e. neutron absorbers, as described in [Boillat et al.](https://doi.org/10.1364/OE.26.015769) and [Carminati et al.](https://doi.org/10.1371/journal.pone.0210300)

The module dialog guides the user in the tuning of the parameters.
In the first tab of the module dialog **Module Settings** do the following:
1. Choose the Averaging method from the pull-down menu. This will be applied every time an averaging operation has to be applied to a stack of images (e.g. to the stack of open beam and dark current images). Options: ImageWeightedAverage, ImageAverage, ImageMedian, ImageMax, ImageMin, ImageSum. Default: ImageWeightedAverage.
2. Choose the Referencing method from the pull-down menu. This allows to choose between the options Norm and LogNorm. The difference between the two options is the computation of the -log to the referenced images, this happens only in the LogNorm option. Default: LogNorm.
3. Select the BB options from the pull-down menu. Options:
   * _noBB_: in absence of BB image to be processed. In this case, the usual flat field correction with dose  normalization is applied.
   * _Interpolate_: in case a sparse set of BB images is acquired and the background for missing measurements is computed by linear interpolation. This is common for tomography, where a sparse tomography with BB is acquired and possibly time series, if BB images are acquired at different time step of the process.
   * _Average_: a stack of BB images is acquired. In this case the stack is averaged according to the Average method, and the same background is corrected for each input.
   * _OneToOne_: in this case each projection input data has an individual BB measure, with one to one correspondence
   * _ExternalBB_: backgrounds are computed in this case elsewhere and can be loaded as _Pre-processed BB images_ in the bottom part of this dialog. This option might be useful when the same BB measurements are used for several datasets, so that the backgrounds are computed once and then re-used for other datasets

Default: _Interpolate_.

4. In case your raw data are tomographic projections, select the first and last angle of the tomographic position.

[[figures/kiptoolScreenShots/BBModule_TAB1.png]]

[[figures/kiptoolScreenShots/BBModule_TAB2.png]]

[[figures/kiptoolScreenShots/BBModule_TAB3.png]]

[Go back up](#imagingmodules)

# MorphSpotCleaning
implements a moorphological filter combined with a smooth threshold to remove outliers, which may appear both as bright or dark spots in the images

[Go back up](#imagingmodules)

# StripeFilter
in this module vertical stripe mitigation is implemented with a combined wavelet and Fourier filtering as described in [Muench et al.](https://doi.org/10.1364/OE.17.008567)


[Go back up](#imagingmodules)

[Return to Image Processing modules](https://github.com/neutronimaging/imagingsuite/wiki/KipTool-manual:-Image-processing)

[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-KipTool)