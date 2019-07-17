[Return to Python bindings manual](User-manual-PyBindings)

``` python
import numpy as np
from imagalg import AverageImage

N=10
a=np.linspace(0,N-1,N)
b=np.linspace(0,N,N+1)
c=np.linspace(0,N+1,N+2)
x,y,z=np.meshgrid(a,b,c)
img=x+y*N+z*N*N

avg=AverageImage()

# Average combination
a = avg.process(img,AverageImage.ImageAverage,[])

# Min combiantion
b =avg.process(img,AverageImage.ImageMin,[])

# Max combination
c=avg.process(img,AverageImage.ImageMax,[])

# Median combination
d =avg.process(img,AverageImage.ImageMedian,[])

# Weighted average
e=avg.process(img,AverageImage.ImageWeightedAverage,[])

plt.subplot(2,3,1)
plt.imshow(a)
plt.title('Average')

plt.subplot(2,3,2)
plt.imshow(b)
plt.title('Min')

plt.subplot(2,3,3)
plt.imshow(c)
plt.title('Max')

plt.subplot(2,3,4)
plt.imshow(d)
plt.title('Median')

plt.subplot(2,3,5)
plt.imshow(e)
plt.title('Weighted Average')

plt.savefig('avgresults.png')
```