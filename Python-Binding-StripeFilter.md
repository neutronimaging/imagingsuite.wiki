# API
## Methods 

## Enums


# Example
``` python
import numpy as np
import skimage.io as io
import matplotlib.pyplot as plt
import imagalg as ia 

sino = io.imread('../../UnitTests/data/woodsino_0200.tif')

sf.configure([sino.shape[1],sino.shape[0]],"daub9", 3, 0.02)

sf2=ia.StripeFilter([sino.shape[1],sino.shape[0]],"daub7",2,0.1)

s2=sino.copy().astype("float32")
sf2.process(s2,ia.eStripeFilterOperation.VerticalComponentFFT)

plt.figure(figsize=[12,5])
plt.subplot(1,3,1)
plt.imshow(sino)

plt.subplot(1,3,2)
plt.imshow(s2)

plt.subplot(1,3,3)
plt.imshow(sino-s2)

plt.tight_layout()

plt.savefig('striperesults.png')
```