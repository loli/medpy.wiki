Previously, you've learned to [load and save medical image with _MedPy_](./IO-basics). That was really easy, wasn't it? But wait until you'll see what power you've just obtained. Take a closer look at the following examples of basic image manipulation.

#### Thresholding
Thresholding is an often used image manipulation task. The goal is to create a binary mask that selects certain voxels based on their intensity values. To e.g. mark all voxels with intensity values greater than 100, you can simply call
```python
mask = image > 100
```
This results in a binary image of the same shape as the original image with *True*-values where the original image's intensity is greater than 100 and *False* values everywhere else.
```python
image.shape
> (91, 109, 91)
mask.shape
> (91, 109, 91)
mask.dtype.type
> numpy.bool_
```
Assuming you have an upper as well as a lower threshold, you can use
```python
mask = (image > 100) & (image < 200)
```
Note the brackets around the expressions, which are required since the logical-`&` is stronger than the `>`.

To obtain a mask for all voxels with a certain intensity value, e.g. 0 in this case, call
```python
mask = 0 == image
```
I use here the `constant-first` notation, but
```python
mask = image == 0
```
would be equivalent, only slightly less readable and fail-safe.

I've talked about the power of numpy and we are actually already using it all the time. Now we will inclue the module itself and use one of its convenient functions to count the number of `True` values in the mask
```python
import numpy
numpy.count_nonzero(mask)
> 60
```

len(mask[mask])

#### Working with a mask
```python
background_mask = image < 20
background_mask.dtype
> numpy.bool
image[background_mask] = 0
image[background_mask].shape
> (364739,)
```

####
```python

```

####
```python

```

####
```python

```