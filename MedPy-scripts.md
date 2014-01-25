<a name="top"/>
_MedPy_ is shipped with a number of python scripts (little programs) that are installed on your system together with _MedPy_. On this page you can find a short overview over these scripts.

**Categories**  
[basic image manipulation](#basic)  
[image volume manipulation](#volume)  
[binary image manipulation](#binary)  
[image filters](#filter)  
[magnetic resonance (MR) related](#mr)  
[graph cut](#gc)  
[scripts requiring ITK](#itk)  
[others](#others)  


<a name="basic"/>
[*&#8593;top*](#top)
#### basic image manipulation
**medpy_info.py**  
Prints basic information about an image to the stdout.

**medpy_convert.py**  
Converts between two image formats. Alternatively can be used to create an empty image by example.

**medpy_create_empty_volume_by_example.py**  
Can be used to create an empty image by example.

**medpy_resample.py**  
Re-samples an image using b-spline interpolation.
<blockquote>!TODO: Fix the script description: Description mentions parameters that do not exist</blockquote>

**medpy_set_pixel_spacing.py**  
Manually set the pixel/voxel spacing of an image.
<blockquote>!TODO: Change script, such that it can work on an image directly</blockquote>

**medpy_diff.py**  
Compares the meta-data and intensity values of two images.

**medpy_grid.py**  
Creates a binary volume containing a regular grid.

**medpy_extract_min_max.py**  
Extracts the min and max intensity values of one or more images.

**medpy_swap_dimensions.py**  
Swap two image dimensions.

<a name="volume"/>
[*&#8593;top*](#top)
#### image volume manipulation
**medpy_extract_sub_volume.py**  
Extracts a sub volume from an image.

**medpy_extract_sub_volume_auto.py**  
Splits a volume into a number of sub volumes along a given dimension. 

**medpy_extract_sub_volume_by_example.py**  
Takes an image and a second image containing a binary mask, then extracts the sub volume of the first image defined by the bounding box of the foreground object in the binary image.

**medpy_join_xd_to_xplus1d.py**  
Joins a number of xD images by adding a new dimension, resulting in a (x+1)D image.

**medpy_split_xd_to_xminus1d.py**  
Splits a xD image into a number of (x-1)D images.

**medpy_stack_sub_volumes.py**  
Stacks a number of sub volumes together along a defined dimension.

**medpy_zoom_image.py**  
Enlarges an image by adding (interpolated) slices.

**medpy_shrink_image.py**  
Reduces an image by simply discarding slices.

**medpy_reslice_3d_to_4d.py**  
Reslices a 3D image formed by stacked up 3D volumes into a real 4D images (as e.g. often necessary for DICOM).

**medpy_dicom_slices_to_volume.py**  
Takes a number of 2D volumes and creates a 3D volume from them.
<blockquote>!TODO: rename and see if works on arbitrary 2D images]</blockquote>

**medpy_dicom_to_4D.py**  
<blockquote>!TODO: Describing text is absolutely unclear: Does it re-slice 3D to 4D OR collect 2D slices into a 4D volume?</blockquote>

<a name="binary"/>
[*&#8593;top*](#top)
#### binary image manipulation
**medpy_merge.py**  
Performs a logical OR on two binary images.

<a name="filter"/>
[*&#8593;top*](#top)
#### image filters
**medpy_gradient.py**  
Gradient magnitude image filter. Output is float.

**medpy_morphology.py**  
Apply binary morphology (dilation, erosion, opening or closing) to a binary image.

**medpy_anisotropic_diffusion.py**  
Apply the edge preserving anisotropic diffusion filter to an image.

**medpy_watershed.py
Applies a watershed filter, results in a label map / region image.
<blockquote>!TODO: Link binary in setup.py</blockquote>

<a name="mr"/>
[*&#8593;top*](#top)
#### magnetic resonance (MR) related
**medpy_apparent_diffusion_coefficient.py**  
Computes the apparent diffusion coefficient (ADC) map from two diffusion weight (DW) volumes acquired with different b-values.

**medpy_intensity_range_standardization.py**  
Standardizes the intensity ranges of a number of MR images and produces a corresponding model that can be applied to new images.


<a name="gc"/>
[*&#8593;top*](#top)
#### graph cut
<blockquote>!TODO: GC based on (and shipped with, ask!) Max-flow/min-cut by Boykov-Kolmogorov algorithm, http://vision.csd.uwo.ca/code/ 3.01</blockquote>
See the [graph-cut tutorial](./Graph_cut_tutorial) for a detailed explanation on how to use these scripts.

**medpy_graphcut_voxel.py**  
Executes a voxel based graph cut. Only supports the boundary term.

**medpy_graphcut_label.py**  
Executes a label based graph cut. Only supports the boundary term.

**medpy_graphcut_label_bgreduced.py**  
Executes a label based graph cut. Only supports the boundary term. Reduces the input image by considering only the region defined by the bounding box around the background markers.

**medpy_graphcut_label_wsplit.py**  
Executes a label based graph cut. Only supports the boundary term. Reduces the memory requirements by splitting the image into a number of sub-volumes. Note that this will result in a non-optimal cut.

**medpy_graphcut_label_w_regional.py**  
Executes a label based graph cut. With boundary and regional term.

**medpy_count_labels.py**  
Counts the number of unique intensity values in an image i.e. the amount of labelled regions.
<blockquote>!TODO: rename to medpy_label_count.py</blockquote>

**medpy_reduce.py**  
Fits the labelled regions of a label map image to a binary segmentation map.
<blockquote>!TODO: Rename this to medpy_label_fit_to_mask.py</blockquote>

**medpy_superimposition.py**  
Takes to label maps and superimpose them to create a new label image with more regions.
<blockquote>!TODO: rename to medpy_label_superimposition.py</blockquote>


<a name="itk"/>
[*&#8593;top*](#top)
#### scripts requiring ITK
All of the scripts in this section require the [ITK Python binding to be installed](./install_itk).

**medpy_itk_smoothing.py**  
Applies the edge preserving anisotropic diffusion filter to an image.

**medpy_itk_gradient.py**  
Applies a gradient magnitude filter.

**medpy_itk_watershed.py**  
Applies a watershed filter, results in a label map / region image.


<a name="others"/>
[*&#8593;top*](#top)
#### others
**medpy_check_marker_intersection.py**  
Special marker intersection check for the MICCAI'12 cardiac segmentation challenge.

**medpy_evaluate_miccai2007.py**  
Performs binary segmentation evaluation according to the MICCAI'07 SLiver challenge.
