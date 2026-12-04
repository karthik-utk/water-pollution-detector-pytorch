# Krishna River Pollution Intelligence System

## Project Overview

The Krishna River Pollution Intelligence System is an AI-based project that explores the use of satellite imagery and water-quality sensor measurements to estimate river turbidity.
The project uses satellite image bands, water indices (NDWI and NDTI), and a Convolutional Neural Network (CNN) built with PyTorch to study patterns associated with water pollution.
The goal is to investigate how geospatial data and machine learning can support river-water quality monitoring.


## Limitations

- Limited sensor readings: The dataset contains 30 sensor records but only three distinct NTU values in the training set. Multiple satellite patches receive the same label from their nearest sensor, limiting label diversity.
- Spatial validation:A geographical train-validation split was used to reduce spatial leakage. However, the validation set contains only two distinct NTU values, and its label distribution differs significantly from the training set.
- Baseline comparison: The CNN achieved a best validation MSE of 0.51, compared with 1.5702 for the majority-label baseline. Although this is an improvement, it does not establish reliable turbidity estimation.
- Prediction limitations: The model underpredicted both validation groups, especially the higher turbidity group. More diverse and reliable sensor measurements are needed to improve generalization.
