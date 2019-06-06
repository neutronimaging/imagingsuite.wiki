# ImagingModules

The ImagingModules library implements the most used image denoising algorithms. From the Image processing tab click the _Add_ button and select the _libImagingModules_ libraries, the following modules are available:
* [BBLogNorm](#bblognorm)
* [MorphSpotCleaning](#morphspotcleaning)
* [StripeFilter](#stripefilter)

# BBLogNorm 
Implements the image referencing with the black body approach: reference normalization with scattering and systematic bias correction by processing dedicated images obtained with interposed grid of "blak bodies", i.e. neutron absorbers, as described in [Boillat et al.](https://doi.org/10.1364/OE.26.015769) and [Carminati et al.](https://doi.org/10.1371/journal.pone.0210300)


[Go back up](#imagingmodules)

# MorphSpotCleaning
implements a moorphological filter combined with a smooth threshold to remove outliers, which may appear both as bright or dark spots in the images

[Go back up](#imagingmodules)

# StripeFilter
in this module vertical stripe mitigation is implemented with a combined wavelet and Fourier filtering as described in [Muench et al.](https://doi.org/10.1364/OE.17.008567)

B. Muench, P. Trtik, F. Marone, M. Stampanoni, Stripe and ring artifact removal with combined wavelet—fourier filtering, Optics Express 17 (10) (2009) 8567. doi:10.1364/oe.17.008567.

[Go back up](#imagingmodules)

[Return to Image Processing modules](https://github.com/neutronimaging/imagingsuite/wiki/KipTool-manual:-Image-processing)

[Return to TOC](https://github.com/neutronimaging/imagingsuite/wiki/User-manual-KipTool)