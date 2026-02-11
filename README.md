Advanced Multivariate Time Series Forecasting using LSTM and Attention
Project Description

This project implements multivariate time series forecasting using:

Baseline LSTM

LSTM with Attention mechanism

The objective is to evaluate whether an attention mechanism improves forecasting performance compared to a standard LSTM model.

Dataset

Synthetic multivariate dataset with the following properties:

Total time steps: 1200
Number of variables: 3
Sequence length: 48
Train split: 80 percent
Test split: 20 percent

Dataset components:

Linear trend
Seasonality with period 24
Seasonality with period 60
Regime shift after time step 800
Gaussian noise

The first variable is used as the prediction target.

Model 1: Baseline LSTM

Input dimension: 3
Hidden dimension: 48
Number of layers: 1
Output dimension: 1

The prediction is made using the final hidden state of the LSTM.

Model 2: Attention LSTM

Input dimension: 3
Hidden dimension: 48
Number of layers: 1

Architecture:

LSTM encoder

Additive attention layer

Context vector computation

Concatenation of:

Last hidden state

Attention context vector

Fully connected output layer

The model learns weighted importance of all past time steps.

Training Configuration

Batch size: 64
Optimizer: Adam
Learning rate: 0.001
Loss function: Mean Squared Error
Epochs: 40
Learning rate scheduler: ReduceLROnPlateau
Early stopping patience: 5
Gradient clipping: 1.0

Evaluation Metrics

Root Mean Squared Error (RMSE)
Mean Absolute Error (MAE)
Mean Absolute Percentage Error (MAPE)

Lower values indicate better performance.

Example Result Format

Baseline LSTM
RMSE: value
MAE: value
MAPE: value percent

Attention LSTM
RMSE: value
MAE: value
MAPE: value percent

Most Influential Time Steps: indices

Attention Interpretation

The attention mechanism assigns weights across all time steps in the input sequence.

Higher weights indicate greater influence on the prediction.

The model typically assigns stronger weights to:

Recent time steps
Seasonal cycle positions
Regime transition regions

This improves interpretability of temporal dependencies.

Technologies Used

Python
PyTorch
NumPy
Scikit-learn
Jupyter Notebook

Conclusion

The project demonstrates:

Implementation of multivariate time series forecasting.

Comparison between baseline and attention-based models.

Quantitative evaluation using multiple metrics.

Interpretability through attention weight analysis.

The attention-enhanced architecture integrates both recent and long-range temporal information to improve forecasting capability.
