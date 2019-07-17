[Return to Python bindings manual](User-manual-PyBindings)
## The Inverse scale space filter
The inverse scale space filter is a powerful denoising filter that is able to remove much of the noise without blurring the edges. More information about the filter and its tuning can be found in the [kip tool manual](https://github.com/neutronimaging/imagingsuite/wiki/KipTool-manual:-AdvancedFilterModules).

## API

### class ISSfilter3D
#### Methods 
- __init()__ - Constructor
- __entropies()__ - Returns a vector with the entropy of each filter iteration.
- __errors()__ - Returns a vector with the error of each filter iteration
- __initialImageType()__ - Returns the type of the initial image using the eInitialImageType enum.
- __regularizationType()__ - Returns the regularization type.
- __process__(img: numpy.ndarray[float32], tau: float=0.125, plambda: float=1.0, palpha: float=0.25, N: int=10, saveIterations: bool=False, itPath: str='iteration_####.tif')
    - img: numpy.ndarray[float32] - the image to be filtered. The operation is in-place, i.e. the result will be returned in this image.
    - tau: float=0.125 - time increment of the solver.
    - plambda: float=1.0 - regularisation parameter lambda.
    - palpha: float=0.25 - regularisation parameter alpha.
    - N: int=10 - number of iterations
    - saveIterations: bool=False - switch to save the iteration images, the mid slice will only be saved. Note this feature is currently not active.
    - itPath: str='iteration_####.tif' - base name of the saved images.
- __setInitialImageType__(arg0: advancedfilters::eInitialImageType) - Sets the type of the initial image using the eInitialImageType enum.
- __setRegularizationType)__(self: advancedfilters.ISSfilter3D, arg0: advancedfilters::eRegularizationType) - Sets the regularization type using eRegularizationType enum.

#### Related enums
- __eInitialImageType__ - Selects the u_0 for the filter processing
    - InitialImageOriginal = eInitialImageType.InitialImageOriginal (__default__) 
    - InitialImageZero = eInitialImageType.InitialImageZero

- __eRegularizationType__ - Selects the type of regularization.
    - RegularizationTV1 = eRegularizationType.RegularizationTV1 (experimental)
    - RegularizationTV2 = eRegularizationType.RegularizationTV2 (__default__)

## Example code
``` python
import numpy as np
import skimage.io as io
import math
import advancedfilters as af

iss=af.ISSfilter3D()

img=io.imread('../../UnitTests/data/frame0000_100x100x100.tif').astype('float32')

# Normalising the image helps as it will result in the same parameter set

m=img.mean()
s=img.std()
img=(img-m)/s

# making a copy to allow comparison (the filter operates in-place)
imgp=img.copy()

iss.setInitialImageType(af.InitialImageOriginal)
N=10
iss.process(imgp, tau=0.1,N=25,plambda=0.04, palpha=0.01)

plt.subplot(2,2,1)
plt.imshow(img[50])
plt.subplot(2,2,2)
plt.imshow(imgp[50])
plt.subplot(2,2,3)
plt.imshow(img[50]-imgp[50])
plt.subplot(2,2,4)
plt.plot(iss.errors())
plt.savefig('issresults.png')

```
Executing this code should produce a plot like this
[[figures/pybind/issresults.png]]