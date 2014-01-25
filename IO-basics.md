`ipython`

```python
 from medpy.io import load, save
```

```python
 load?
 image, header = load('image.nii.gz')
```

```python
 # threshold image, setting all voxel intensities >= 100 to True, all others to False
 thresholded_image = image >= 100
```

