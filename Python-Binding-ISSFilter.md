[Return to Python bindings manual](User-manual-PyBindings)
## The Inverse scale space filter
The inverse scale space filter is a powerful denoising filter that is able to remove much of the noise without blurring the edges. More information about the filter and its tuning can be found in the [kip tool manual](https://github.com/neutronimaging/imagingsuite/wiki/KipTool-manual:-AdvancedFilterModules).

## API
class ISSfilter3D(pybind11_builtins.pybind11_object)
 |  Method resolution order:
 |      ISSfilter3D
 |      pybind11_builtins.pybind11_object
 |      builtins.object
 |  
 |  Methods defined here:
 |  
 |  __init__(...)
 |      __init__(self: advancedfilters.ISSfilter3D) -> None
 |  
 |  entropies(...)
 |      entropies(self: advancedfilters.ISSfilter3D) -> List[float]
 |      
 |      Returns a vector with the entropy of each filter iteration
 |  
 |  errors(...)
 |      errors(self: advancedfilters.ISSfilter3D) -> List[float]
 |      
 |      Returns a vector with the error of each filter iteration
 |  
 |  initialImageType(...)
 |      initialImageType(self: advancedfilters.ISSfilter3D) -> advancedfilters::eInitialImageType
 |      
 |      Returns the type of the initial image using the eInitialImageType enum.
 |  
 |  process(...)
 |      process(self: advancedfilters.ISSfilter3D, img: numpy.ndarray[float32], tau: float=0.125, plambda: float=1.0, palpha: float=0.25, N: int=10, saveIterations: bool=False, itPath: str='iteration_####.tif') -> None
 |      
 |      Computes a combined image using the selected method
 |  
 |  regularizationType(...)
 |      regularizationType(self: advancedfilters.ISSfilter3D) -> advancedfilters::eRegularizationType
 |      
 |      Returns the regularization type.
 |  
 |  setInitialImageType(...)
 |      setInitialImageType(self: advancedfilters.ISSfilter3D, arg0: advancedfilters::eInitialImageType) -> None
 |      
 |      Sets the type of the initial image using the eInitialImageType enum.
 |  
 |  setRegularizationType(...)
 |      setRegularizationType(self: advancedfilters.ISSfilter3D, arg0: advancedfilters::eRegularizationType) -> None
 |      
 |      Sets the regularization type using eRegularizationType enum.
 |  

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
![ISS result](figures/pybind/issresults.png)