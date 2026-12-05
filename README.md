# Krishna River Pollution Intelligence System

## 1. Project Overview

The Krishna River Pollution Intelligence System is a machine learning project that explores how satellite imagery can be used to estimate river turbidity.

Turbidity measures how cloudy or unclear water is due to suspended particles. Monitoring turbidity can help identify areas that may require further water-quality investigation.

The project uses Sentinel-2 satellite imagery and water-quality sensor readings to train a Convolutional Neural Network (CNN) that predicts turbidity in Nephelometric Turbidity Units (NTU).

The objective is to explore whether satellite-derived features can help estimate water quality across river regions where direct sensor measurements are limited.

## 2. Data Used

### Sentinel-2 Satellite Data
The project uses satellite imagery containing four spectral bands:

- **B02:** Blue
- **B03:** Green
- **B04:** Red
- **B08:** Near-Infrared

NDWI and NDTI indices are calculated from the satellite bands to extract additional water-related spectral information.

### Simulated Water-Quality Sensor Data

The project uses simulated sensor records containing:
- Station ID
- Latitude and longitude
- Turbidity values (NTU)

These simulated readings are used to assign turbidity labels to satellite patches based on the nearest sensor location.

**Note:** The sensor readings are simulated and do not represent actual field measurements collected from the Krishna River.

## 3. Project Workflow

1. **Satellite data loading:** Read the Sentinel-2 bands using Rasterio.
2. **Index calculation:** Calculate NDWI and NDTI from the spectral bands.
3. **Patch extraction:** Divide the satellite data into non-overlapping 32 × 32 pixel patches.
4. **Sensor-based labelling:** Find the nearest sensor to each patch centre and assign its NTU reading as the patch label.
5. **Dataset preparation:** Convert patches and labels into PyTorch tensors.
6. **CNN development:** Use convolutional layers to learn spatial and spectral patterns from the six-channel input.
7. **Model training:** Train the CNN using Mean Squared Error (MSE) loss and the Adam optimizer.
8. **Model evaluation:** Evaluate the model using a geographical train-validation split and compare it against a simple majority-label baseline.

## 4. Model Results

The CNN was evaluated using a spatial train-validation split.

| Evaluation metric | Validation MSE |
|---|---:|
| Predict-the-training-mean baseline | 2.21 |
| Majority-label baseline validation MSE | 1.57 |
| Best CNN validation MSE | 0.51 |

### Validation prediction analysis

| Actual turbidity (NTU) | Validation patches | Mean predicted NTU |
|---:|---:|---:|
| 176.76 | 37 | 137.04 |
| 293.60 | 518 | 221.79 |

The CNN achieved a lower validation MSE than the majority-label baseline. However, the prediction analysis shows that the model underestimated both validation turbidity groups.

## 5. Limitations

- **Limited label diversity:** Although the dataset contains 30 sensor records, the training labels contain only three distinct NTU values. Many satellite patches receive identical labels from their nearest sensor, which limits the diversity of the training data.

- **Nearest-sensor labelling:** Assigning the nearest sensor's measurement to an entire patch assumes that the sensor reading represents the surrounding area. Actual turbidity may vary within that area.

- **Spatial validation:** A geographical split was used to reduce spatial leakage between training and validation data. However, the validation set contains only two distinct NTU values, and its label distribution differs from the training set.

- **Prediction underestimation:** The model underestimated both validation groups. The mean prediction was 137.04 NTU for the 176.76 NTU group and 221.79 NTU for the 293.60 NTU group.

- **Further validation needed:** More geographically distributed sensor measurements and independent validation data are needed before the model can be considered reliable for real-world river monitoring.

## 6. Conclusion

This project demonstrates an experimental approach to combining satellite imagery, geographical information and deep learning for turbidity estimation.

The CNN performed better than the majority-label baseline in the current spatial validation experiment. However, limited sensor-label diversity and prediction underestimation show that further improvements and validation are necessary before practical deployment.
