These objectives were collectively agreed upon through the GloBIAS-Carpentries workgroup.

The objectives below should be phrased in the perspective of the learner:
> By the end of the episode, learners will be able to …

## 1. Introduction
### Main Motivation:
- Learners will be able to explain the need for image processing and analysis in the context of biological research

### Concept of Workflow:
- Learners will be able to explain the concept of a workflow in image processing and analysis and list common building blocks.

## 2. Image Basics
### Types of Images

- Learners will be able to describe the main differences between typical fluorescence bioimages and scientific (like histological staining) and non-scientific (like camera pictures) RGB images.
- Learners will be able to explain how some aspects of image origin and formation can influence downstream analysis

### Image as a Matrix
- Learners will be able to load images into Python represented as n-dimensional arrays via [BioIO](https://bioio-devs.github.io/bioio/)
- Learners will be able to display pixel values from a [NumPy](https://numpy.org/) array 
- Learners will be able to extract and interpret an image's shape 
- Learners will be able to find an image's min, max, and mean pixel value

### Bit Depth and pixel data type
- Learners will be able to explain the significance of bit depth in images and how it affects image quality and memory footprint
- Learners will be able to explain how bit depth and data type (_dtype_) determine the range of valid pixel values in an image.
   - Learners will be able to provide examples of valid values for different NumPy array data type.
   - Learners will be able to explain the link between bit depth, data type and possible values present in an image
   - Learners will be able to present examples of bit depth, data type, shape and values for common bioimages.

## 3. Reading Images
### Working with proprietary file formats
- Learners will be able to find relevant documentation to load different proprietary file formats
- Learners will be able to identify common proprietary microscopy file formats and understand how tools like [BioIO](https://bioio-devs.github.io/bioio/) support working with these formats

### Image Metadata
- Learners will be able to extract relevant information from image metadata (channel names, stage positions, time frames…)

### Physical Units from Metadata
- Learners will be able to extract physical units from image metadata (ZYX and time) with [BioIO](https://bioio-devs.github.io/bioio/)
- Learners will be able to manually estimate the size of an object in a bioimage in pixel size and physical units.

## 4. Image Exploration
### Histogram and Quality Control
- Learners will be able to create and visualize a histogram with [Matplotlib](https://matplotlib.org/)
- Learners will be able to identify common problems with image quality by looking at histograms (saturation, clipping, dynamic range)

### Display Adjustment
- Learners will be able to explain the relationship between pixel intensity values, color maps (LUT) and physical fluorescence channels.
- Learners will be able to describe how adjusting image display settings, including brightness, contrast, applying color maps, and windowing, affects the data
- Learners will be able to distinguish between linear and non-linear adjustments such as gamma correction

### Image coordinates, Slicing and Projections
- Learners will be able to explain the importance of slicing, subsampling, and projections in image analysis.
- Learners will be able to use image coordinates to access individual values and slices of [NumPy](https://numpy.org/) arrays.
- Learners will be able to select a subset of time frames of [NumPy](https://numpy.org/) arrays using slicing
- Learners will be able to generate simple projections of [NumPy](https://numpy.org/) arrays (max, time)

### Visualization with [Matplotlib](https://matplotlib.org/)
- Learners will be able to visualize a single 2D [NumPy](https://numpy.org/) array with [Matplotlib](https://matplotlib.org/)
- Learners will be able to display images using different [Matplotlib](https://matplotlib.org/) colormaps (i.e. LUTs) and contrast settings.
- Learners will be able to display several images next to each other with [Matplotlib](https://matplotlib.org/) subplots
- Learners will be able to add a colorbar to a displayed image with [Matplotlib](https://matplotlib.org/)

### Multi-dimensional Image Visualization with [Napari](https://napari.org/)
- Learners will be able to open a [Napari](https://napari.org/) window and add one or more (multi-dimensional) images to it

## 5. Preprocessing and Filtering
### Histogram Normalization and Equalization
- Learners will be able to apply histogram normalization and equalization to facilitate downstream image segmentation
- Learners will be able to choose when normalization and equalization is appropriate (batch normalization of intensities)

### Filters and Noise in a workflow
- Learners will be able to explain the concept of a filter and its effects on the image data (theoretical explanation of kernels)
- Learners will be able to define the concept of noise and background in images
- Learners will be able to apply techniques like gaussian, mean or median filtering to remove noise from an image
- Learners will be able to use edge filter (or [DoG](https://en.wikipedia.org/wiki/Blob_detection#The_difference_of_Gaussians_approach)/[LoG](https://en.wikipedia.org/wiki/Blob_detection#The_Laplacian_of_Gaussian) filter) to highlight object edges (or spots) in an image

## 6. Processing (Segmentation)
### Types of Segmentation
- Learners will be able to choose between semantic and instance segmentation, and detection, according to the goals of an analysis

### Thresholding Techniques
- Learners will be able to compare manual and algorithmic thresholding techniques with their implications for reproducibility

### Labeling with Connected Components
- Learners will be able to identify connected pixels in images to identify objects of interest
- Learners will be able to apply labeling techniques using connected components
- Learners will be able to visualize labeled objects as an overlay of raw data

## 7. Post-processing with Filters
### Cleaning Segmentation
- Learners will be able to utilize post-processing filters such as watershed, fill holes, opening/closing techniques, and removing objects touching image borders to improve objects segmentation for later measurements

## 8. Measurements
### Shape and Size Metrics
- Learners will be able to use [`regionprops`](https://scikit-image.org/docs/0.24.x/api/skimage.measure.html#skimage.measure.regionprops) from [scikit-image](https://scikit-image.org/) to extract object-level measurements such as area, count, centroid, and circularity

### Intensity Measurements
- Learners will be able to measure the mean and standard deviation of an object's intensity

### Exporting Data
- Learners will be able to export processed data for further analysis as `csv` / `txt` files
- Learners will be able to export result images as TIF files using [BioIO](https://bioio-devs.github.io/bioio/)

## 9. Validation
### Concept of Validation
- Learners will be able to explain the concept of validation in image processing
- Learners will be able to critically assess the segmentation results using appropriate validation techniques

## 10. Capstone Challenge
### Handling Multiple Images and workflows
- Learners will be able to combine multiple processing steps into a reproducible workflow
- Learners will be able to apply an existing workflow to several images in a batch analysis
