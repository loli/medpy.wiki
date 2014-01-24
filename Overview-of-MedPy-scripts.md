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
Resample an image using bspline for interpolation. [!Description mentions parameters that do not exist!]
* medpy_set_pixel_spacing.py
Manually set the pixel/voxel spacing of an image. [!Change, such that it can work on an image directly]

image filters
-------------
* medpy_gradient.py
Gradient magnitude image filter. Output is float.
* medpy_morphology.py
Apply binary morphology (dilation, erosion, opening or closing) to a binary image.
* medpy_anisotropic_diffusion.py
Apply the edge preserving anisotropic diffsuion filter to an image.

medpy_extract_sub_volume.py

medpy_join_xd_to_xplus1d.py
medpy_apparent_diffusion_coefficient.py   medpy_gradient.py                         medpy_merge.py
medpy_check_marker_intersection.py        medpy_graphcut_label_bgreduced.py         medpy_morphology.py
medpy_convert.py                          medpy_graphcut_label.py                   medpy_reduce.py
medpy_count_labels.py                     medpy_graphcut_label_w_regional.py        medpy_resample.py
medpy_create_empty_volume_by_example.py   medpy_graphcut_label_wsplit.py            medpy_reslice_3d_to_4d.py
medpy_dicom_slices_to_volume.py           medpy_graphcut_voxel.py                   medpy_set_pixel_spacing.py
medpy_dicom_to_4D.py                      medpy_grid.py                             medpy_shrink_image.py
medpy_diff.py                             medpy_info.py                             medpy_split_xd_to_xminus1d.py
medpy_evaluate_miccai2007.py              medpy_intensity_range_standardization.py  medpy_stack_sub_volumes.py
medpy_extract_min_max.py                  medpy_itk_gradient.py                     medpy_superimposition.py
medpy_extract_sub_volume_auto.py          medpy_itk_smoothing.py                    medpy_swap_dimensions.py
medpy_extract_sub_volume_by_example.py    medpy_itk_watershed.py                    medpy_zoom_image.py