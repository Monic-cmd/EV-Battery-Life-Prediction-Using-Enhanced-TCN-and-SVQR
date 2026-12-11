# EV-Battery-Life-Prediction-Using-Enhanced-TCN-and-SVQR

# EV Lithium Battery Life Prediction Using Enhanced TCN and SVQR

### Uncertainty-Aware State of Health (SoH) Estimation for Electric Vehicle Batteries

## 📌 Project Overview

This project presents a hybrid deep learning and machine learning framework for predicting the State of Health (SoH) of Electric Vehicle (EV) lithium-ion batteries.

The proposed **Enhanced Temporal Convolutional Network (TCN) integrated with Support Vector Quantile Regression (SVQR)** estimates battery health while providing uncertainty-aware predictions through conditional quantile estimation.

Unlike conventional regression models that provide only a single prediction, the proposed approach generates lower, median, and upper quantile predictions to construct nominal 80% prediction intervals.

## 🎯 Objectives

- Predict the State of Health (SoH) of EV lithium-ion batteries.
- Capture nonlinear relationships between battery characteristics and degradation.
- Improve feature representation using an Enhanced TCN architecture.
- Estimate conditional quantiles using kernelized SVQR.
- Generate prediction intervals to represent predictive uncertainty.
- Evaluate model performance using regression and uncertainty metrics.

## 🧠 Proposed Methodology

The proposed framework consists of three major stages:

**1. Data Preprocessing and Feature Engineering**
- Load and analyze the EV battery degradation dataset.
- Remove identifier and potentially target-leaking features.
- Handle categorical variables using One-Hot Encoding.
- Apply StandardScaler using training data only.
- Generate five domain-specific engineered features.

**2. Enhanced Temporal Convolutional Network (TCN)**

The Enhanced TCN extracts meaningful nonlinear feature representations using:
- Three residual causal convolutional blocks.
- Dilated convolutions with dilation factors 1, 2, and 4.
- Squeeze-and-Excitation (SE) channel attention.
- Global Average Pooling (GAP).
- Global Max Pooling (GMP).
- A 128-dimensional latent representation.

**3. Support Vector Quantile Regression (SVQR)**

The extracted representations are passed through a Nyström-approximated Radial Basis Function (RBF) kernel.

The SVQR model estimates three conditional quantiles:

- q = 0.1 – Lower quantile.
- q = 0.5 – Median prediction.
- q = 0.9 – Upper quantile.

A non-crossing correction ensures the predicted quantiles remain in ascending order.

## 📊 Dataset Description

**Dataset:** `ev_battery_degradation_v1.csv`

The project specification describes 10,000 electric vehicle battery records.

| Attribute | Description |
|---|---|
| Target variable | SoH_Percent |
| Number of records | 10,000 |
| Training data | 8,000 records |
| Testing data | 2,000 records |
| SoH range | 73.74%–100.00% |
| Mean SoH | 95.81% |

### Engineered Features

Five additional battery-domain features are developed:

1. `Cycles_Per_Month`
2. `Thermal_Resistance_Stress`
3. `Fast_Charge_Cycles`
4. `Discharge_Power_kW_Est`
5. `Temp_Deviation_From_25C`

These features represent charging intensity, thermal-ohmic stress, fast-charging exposure, estimated discharge power, and temperature deviation.

## 🛠️ Technologies Used

- Python
- Deep Learning
- Machine Learning
- Temporal Convolutional Networks (TCN)
- Support Vector Quantile Regression (SVQR)
- Nyström Kernel Approximation
- Radial Basis Function (RBF)
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- PyTorch / TensorFlow (confirm the framework used in the implementation)

## ⚙️ Model Evaluation

The proposed framework is evaluated using the following metrics:

**Point Prediction Metrics**
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

**Prediction Interval Metrics**
- Prediction Interval Coverage Probability (PICP)
- Mean Prediction Interval Width (MPIW)
- Quantile Pinball Loss

**Interpretability**
- Permutation Feature Importance

## 📈 Expected Outputs

The project evaluation includes:

- Predicted versus actual battery SoH comparison.
- Median SoH prediction with nominal 80% prediction intervals.
- Residual error distribution.
- Model performance comparison between Enhanced TCN, standalone SVQR, and hybrid Enhanced TCN–SVQR.
- Permutation feature importance visualization.

*Note: Final performance claims must be based on measured held-out test results.*

## 🚀 Project Workflow

```text
EV Battery Dataset
        |
        v
Data Preprocessing
        |
        v
Feature Engineering
        |
        v
Enhanced TCN
        |
        v
128-D Feature Representation
        |
        v
Nyström RBF Kernel
        |
        v
SVQR Quantile Estimation
        |
        v
Non-Crossing Correction
        |
        v
Battery SoH Prediction
        |
        v
80% Prediction Interval
        |
        v
Performance Evaluation
```

## 🔬 Future Enhancements

- Integrate multivariate battery time-series measurements.
- Explore chemistry-aware battery health prediction.
- Improve uncertainty calibration using conformal prediction.
- Investigate ensemble-based uncertainty estimation.
- Evaluate model performance across different battery operating conditions.
- Optimize inference for embedded Battery Management Systems (BMS).

## ⚠️ Limitations

- Dataset provenance and measurement protocols require further documentation.
- The final input feature dimensionality needs verification.
- Grouped or chronological validation may be necessary for repeated battery measurements.
- Quantile prediction intervals do not independently separate epistemic and aleatoric uncertainty.
- Real-world deployment requires additional validation and safety testing.

## 👨‍💻 Project Information

**Project Title:** EV Lithium Battery Life Prediction Using Enhanced TCN and SVQR

**Domain:** Artificial Intelligence | Deep Learning | Electric Vehicles | Battery Management Systems

**Approach:** Hybrid Enhanced TCN–SVQR

**Application:** Electric Vehicle Battery State of Health Estimation

## 📄 License

Specify an appropriate open-source license before publishing this repository.

---

**Disclaimer:** This project is intended for research and predictive analysis. Predictions should not be used as the sole basis for safety-critical battery management decisions without appropriate validation.
