# Galaxy Morphology Classification Using CNN

## Overview

This project develops a deep learning-based image classification system for identifying galaxy morphological types from astronomical images.

A Convolutional Neural Network (CNN) is used to extract visual features and classify galaxies according to their morphological characteristics.

The project combines computational astrophysics, astronomical image analysis and computer vision.

## Objectives

- Develop a CNN-based galaxy image classification model.
- Identify different galaxy morphological categories.
- Perform astronomical image preprocessing.
- Implement individual image prediction.
- Perform batch testing on multiple galaxy images.
- Generate prediction confidence scores.
- Compare predicted labels with actual morphological classifications.

## Methodology

The classification framework involves:

1. Loading astronomical galaxy images.
2. Preprocessing images for CNN input.
3. Extracting morphological features using convolutional layers.
4. Learning galaxy representations through deep learning.
5. Predicting galaxy morphological categories.
6. Evaluating predictions using test images.
7. Visualizing classification results and confidence scores.

## Galaxy Categories

The classification system explores morphological categories including:

- Smooth, Completely Round
- Smooth, In-between
- Disk, Edge-on
- Disk, Face-on
- Spiral, Tight
- Spiral, Medium
- Spiral, Loose
- Irregular

## Experimental Results

The model was tested using individual galaxy images and batch image prediction.

Demonstrated results include:
- Individual image prediction confidence: 90.97%.
- Batch testing with 8 astronomical images.
- Successful predictions across multiple morphological categories.
- Confidence scores displayed for individual predictions.

Previously reported overall model accuracy: 95.97%.

## Technologies

- Python
- Convolutional Neural Networks
- Deep Learning
- Computer Vision
- NumPy
- Matplotlib
- Astronomical Image Processing

## Applications

- Automated galaxy morphology classification.
- Astronomical image analysis.
- Large-scale galaxy surveys.
- Computational astrophysics.
- Machine learning applications in astronomy.

## Future Improvements

- Expand training using larger astronomical datasets.
- Evaluate performance using precision, recall and F1-score.
- Investigate transfer learning architectures.
- Explore applications to Galaxy Zoo datasets.
- Develop automated galaxy classification pipelines for large astronomical surveys.
