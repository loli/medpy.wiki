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


```python
mask = image > 100 & image < 200
```

```python
mask = 0 == image
```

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