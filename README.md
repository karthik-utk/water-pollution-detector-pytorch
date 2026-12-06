# Turbidity Estimation from Sentinel-2 Patches (PyTorch)

## 1. Project Overview

This project explores how satellite imagery and deep learning can be combined to estimate river turbidity.

Turbidity measures how cloudy or unclear water is due to suspended particles. Monitoring turbidity can help identify areas that may require further water-quality investigation.

The project uses real Sentinel-2 satellite bands, simulated water-quality sensor readings and a PyTorch Convolutional Neural Network (CNN) to estimate turbidity in Nephelometric Turbidity Units (NTU).

The objective is to explore whether satellite-derived spectral features can help estimate water quality across river regions where direct sensor measurements are limited.

This is an experimental project, not a validated real-world water-quality monitoring system.

## 2. Data Used

### Sentinel-2 Satellite Data

The project uses four real Sentinel-2 spectral bands:

- **B02:** Blue
- **B03:** Green
- **B04:** Red
- **B08:** Near-Infrared

Two additional spectral indices are calculated:

- **NDWI (Normalized Difference Water Index):** Uses Green (B03) and Near-Infrared (B08) bands to help identify water bodies.
- **NDTI (Normalized Difference Turbidity Index):** Uses Red (B04) and Green (B03) bands to identify spectral patterns that may be related to turbidity.

The four original bands and two calculated indices are combined to create a six-channel input for the CNN.

**Important data clarification:** The four Sentinel-2 bands are real satellite data. The `Jul_polluted.tif` file is an artificial reference raster used for geographical transformation and alignment checks. Its pixel values are not used as CNN input.

### Simulated Water-Quality Sensor Data

The project uses simulated sensor records containing:

- Station ID
- Latitude and longitude
- Turbidity values (NTU)

The nearest sensor's NTU reading is assigned as the label for each satellite patch.

**Note:** These sensor readings are simulated and do not represent actual field measurements collected from the Krishna River.

## 3. Data and Setup

The satellite band files, artificial reference raster and simulated sensor CSV are not included in this repository.

The notebook currently expects the following files in the Google Colab `/content/` directory:

- `B02.tiff`
- `B03.tiff`
- `B04.tiff`
- `B08.tiff`
- `Jul_polluted.tif`
- `Jul_sensors.csv`

Place the required files in the expected directory before running the notebook.

Install the required Python packages using:

```bash
pip install -r requirements.txt
```

### Requirements

The `requirements.txt` file contains:

```text
torch
numpy
rasterio
```

## 4. Project Workflow

1. **Satellite data loading:** Read the four Sentinel-2 bands using Rasterio.
2. **Index calculation:** Calculate NDWI and NDTI from the spectral bands.
3. **Patch extraction:** Divide the satellite data into non-overlapping 32 × 32 pixel patches.
4. **Sensor-based labelling:** Calculate each patch's geographical centre, find its nearest sensor using the Haversine formula and assign that sensor's NTU reading as the patch label.
5. **Dataset preparation:** Combine the four satellite bands and two indices into six-channel patches and convert patches and labels into PyTorch tensors.
6. **CNN development:** Use convolutional layers to learn spatial and spectral patterns from the six-channel input.
7. **Label standardization:** Standardize NTU labels using the training dataset's mean and standard deviation.
8. **Model training:** Train the CNN using Mean Squared Error (MSE) loss and the Adam optimizer.
9. **Model evaluation:** Evaluate the model using a spatial train-validation split and compare it against predict-the-mean and majority-label baselines.

### Spatial Train-Validation Split

To reduce spatial leakage, patches are divided geographically:

- Training uses patches with column positions below 1984.
- Validation uses patches with column positions at or above 2016.
- The 32-pixel gap between these regions is excluded from both datasets.

The resulting dataset contains 2,294 training patches, 555 validation patches and 37 excluded patches.

## 5. Model Results

The CNN was trained for 15 epochs. The best validation result was obtained at epoch 4.

The following MSE values are calculated using standardized NTU labels.

| Evaluation metric | Validation MSE |
|---|---:|
| Predict-the-training-mean baseline | 2.21 |
| Majority-label baseline | 1.57 |
| Best CNN validation MSE | **0.66** |

The CNN achieved a lower validation MSE than both baselines in this experiment.

However, the best epoch was selected using the validation set itself. Therefore, this score should not be treated as an unbiased estimate of performance on completely unseen data.

### Validation Prediction Analysis

The best saved CNN checkpoint was used to predict NTU values for the spatial validation dataset.

| Actual turbidity (NTU) | Validation patches | Mean predicted NTU |
|---:|---:|---:|
| 176.76 | 37 | 156.16 |
| 293.60 | 518 | 235.10 |

The model underestimated both validation turbidity groups. The underestimation was more noticeable for the higher pollution group, where the mean prediction was approximately 58.50 NTU below the actual value.

## 6. Limitations

- **Limited label diversity:** Although the dataset contains 30 sensor records, only three distinct NTU values are represented in the training labels. Many satellite patches receive identical labels from their nearest sensor, limiting the diversity of the training data.
- **Nearest-sensor labelling:** Assigning the nearest sensor's measurement to an entire patch assumes that the sensor reading represents the surrounding area. Actual turbidity may vary within that area.
- **Spatial validation:** Training uses columns below 1984, while validation uses columns at or above 2016. The 32-pixel gap is excluded to reduce spatial leakage between the two datasets.
- **Imbalanced validation labels:** Of the 555 validation patches, 518 (approximately 93.3%) have an NTU label of 293.60, while only 37 have a label of 176.76. Therefore, the validation score mostly reflects model performance on the 293.60 NTU group rather than balanced performance across turbidity levels.
- **Validation-based model selection:** The best epoch was selected using validation loss. Since the same validation set was used for model selection and evaluation, the reported best validation MSE of 0.66 may be optimistically biased. There is no separate independent test set.
- **Prediction underestimation:** The model underestimated both validation groups. The mean prediction was 156.16 NTU for the 176.76 NTU group and 235.10 NTU for the 293.60 NTU group.
- **Further validation needed:** More geographically distributed real sensor measurements, a wider range of NTU values and an independent test dataset are needed before the model can be considered reliable for real-world river monitoring.

## 7. Conclusion

This project demonstrates an experimental approach to combining real satellite spectral data, geographical information, simulated sensor labels and deep learning for turbidity estimation.

The CNN performed better than both baseline models in the current spatial validation experiment. However, limited label diversity, imbalanced validation data, fluctuating validation loss and prediction underestimation show that further improvements and independent validation are necessary before practical deployment.
