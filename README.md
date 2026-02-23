# Corner-Detection-and-Automatic-Thresholding-using-Python

This project focuses on analyzing the interaction between the SUSAN (Smallest Univalue Segment Assimilating Nucleus) corner detection algorithm and an automated threshold selection method using the Convex Hull algorithm. The objective was to classify image regions into corners, edges, and homogeneous areas through score analysis and histogram-based thresholding.

1. SUSAN Corner Detection

Implemented the SUSAN corner detection algorithm to compute the likelihood of each pixel representing a corner.

The algorithm evaluates the similarity of pixels within a circular mask around each nucleus pixel. Based on intensity comparisons controlled by the parameter t, it generates response scores:

Low scores → Likely corners

Medium scores → Likely edges

High scores → Homogeneous regions

The resulting histogram naturally forms three clusters corresponding to these structural regions.

2. Automatic Threshold Detection using Convex Hull

To automatically separate the three clusters in the histogram, the Convex Hull algorithm was implemented as a threshold selection mechanism.

Extracted convex hull segments from the histogram distribution.

Computed interpolated hull values for each intensity level.

Determined the optimal threshold by identifying the maximum deviation between the histogram and the convex hull curve.

Split the histogram into two regions based on the computed threshold.

The convex hull procedure was applied twice to generate two thresholds, enabling segmentation into three distinct regions.

3. Image Segmentation and Visualization

Using the two computed thresholds, the SUSAN score image was segmented into:

- Corner Region (lowest scores)

- Edge Region (intermediate scores)

- Homogeneous Region (highest scores)

Three output images corresponding to these regions were generated, effectively isolating structural features of the input image.

This project demonstrates a complete vision processing pipeline, integrating feature detection with automated statistical thresholding to classify structural image components efficiently and objectively.
