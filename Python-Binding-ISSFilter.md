[Return to Python bindings manual](User-manual-PyBindings)

![]([[figures/pybind/issresults.png]])

``` python
import os
import sys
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
iss.process(imgp, tau=0.05,N=N,plambda=0.04, palpha=0.01)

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