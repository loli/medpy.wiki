(under construction)
MedPy is shipped with a number of python scripts (little programs) that are installed on your system together with MedPy. On this page you can find a short overview over these scripts, classified into categories.

basic image manipulation
------------------------
* medpy_info.py
Prints basic information about an image to the stdout.
* medpy_convert.py
Converts between two image formats. Alternatively can be used to create an empty image by example.
* medpy_create_empty_volume_by_example.py
Can be used to create an empty image by example. [! Already available through MedPy convert!]
* medpy_resample.py
Resamples an image using bspline for interpolation. [!Description mentions parameters that do not exist!]
* medpy_set_pixel_spacing.py
Manually set the pixel/voxel spacing of an image. [!Change, such that it can work on an image directly]
* medpy_diff.py
Compares the meta-data and intensity values of two images.
* medpy_grid.py
Creates a binary volume containing a regular grid.
* medpy_extract_min_max.py
Extracts the min and max intensity values of one or more images.


image volume manipulation
-------------------------
* medpy_extract_sub_volume.py
Extracts a sub volume from an image.
* medpy_extract_sub_volume_auto.py
Splits a volume into a number of sub volumes along a given dimension. 
* medpy_extract_sub_volume_by_example.py
Takes an image and a second image containing a binary mask, then extracts the sub volume of the first image defined by the bounding box of the foreground obect in the binary image.
* medpy_join_xd_to_xplus1d.py
Joins a number of xD images by adding a new dimension, resulting in a (x+1)D image.
* medpy_split_xd_to_xminus1d.py
Splits a xD image into a number of (x-1)D images.
* medpy_stack_sub_volumes.py
Stacks a number of sub volumes together along a defined dimension.
* medpy_zoom_image.py
Enlarges an image by adding (interpolated) slices.
* medpy_shrink_image.py
Reduces an image by simply discarding slices.
* medpy_reslice_3d_to_4d.py
Reslices a 3D image formed by stacked up 3D volumes into a real 4D images (as e.g. often necessary for DICOM).
* medpy_dicom_slices_to_volume.py
Takes a number of 2D volumes and creates a 3D volume from them [!rename and see if works on arbitrary 2D images].
* medpy_dicom_to_4D.py
[!Describing text is absolutely unclear: Does it reslice 3D to 4D OR collect 2D slices into a 4D volume? Correct!]

binary image manipulation
-------------------------
* medpy_merge.py
Performs a logical OR on two binary images.

image filters
-------------
* medpy_gradient.py
Gradient magnitude image filter. Output is float.
* medpy_morphology.py
Apply binary morphology (dilation, erosion, opening or closing) to a binary image.
* medpy_anisotropic_diffusion.py
Apply the edge preserving anisotropic diffsuion filter to an image.

magnetic resonance (MR) related
-------------------------------
* medpy_apparent_diffusion_coefficient.py
Computes the apparent diffusion coefficient (ADC) map from two diffusion weight (DW) volumes acquired with different b-values.
* medpy_intensity_range_standardization.py
Standarizes the intensity ranges of a number of MR images and produces a corresponding model that can be applied to new images.

graph cut
---------
medpy_graphcut_label_bgreduced.py
medpy_graphcut_label.py
medpy_count_labels.py
medpy_reduce.py
medpy_graphcut_label_w_regional.py
medpy_graphcut_label_wsplit.py
medpy_graphcut_voxel.py

others
------
* medpy_check_marker_intersection.py
Special marker intersection check for the MICCAI'12 cardiac segmentation challenge.
* medpy_evaluate_miccai2007.py
Performs binary segmentation evaluation according to the MICCAI'07 SLiver challenge.


                
                  medpy_itk_gradient.py                     medpy_superimposition.py
          medpy_itk_smoothing.py                    medpy_swap_dimensions.py
    medpy_itk_watershed.py                    