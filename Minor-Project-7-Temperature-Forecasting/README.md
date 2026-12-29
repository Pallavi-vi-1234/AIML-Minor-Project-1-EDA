# Minor Project 7: Next-Day Temperature Forecasting with Recurrent Neural Networks

**Student:** M Pallavi  
**Course:** UNLOX Minor Project 7  
**Date:** 29 December 2026

## 1. Problem and Dataset
Predict next-day minimum temperature using previous days.
Dataset: Melbourne Daily Minimum Temperatures (1981–1990), 3,650 days.

## 2. Data Preparation
- Sliding windows: 7, 30 and 90 days.
- Chronological split: 70% training, 15% validation, 15% testing.
- Mean and standard deviation calculated using training data only.

## 3. Models
- Naive baseline
- MLP
- Vanilla RNN
- GRU
- LSTM

Training used Adam, MSE loss, learning rate 0.005, dropout 0.2, gradient clipping and early stopping.

## 4. Results

| Model | Window | Test MAE | Test RMSE |
|---|---:|---:|---:|
| Naive | 1 | 2.036 | 2.572 |
| MLP | 7 | 1.755 | 2.273 |
| RNN | 7 | 1.724 | 2.222 |
| GRU | 7 | 1.729 | 2.233 |
| LSTM | 7 | 1.727 | 2.226 |
| MLP | 30 | 1.760 | 2.276 |
| RNN | 30 | 1.737 | 2.230 |
| GRU | 30 | 1.721 | 2.212 |
| LSTM | 30 | 1.714 | 2.202 |
| MLP | 90 | 1.789 | 2.309 |
| RNN | 90 | 1.734 | 2.219 |
| GRU | 90 | 1.707 | 2.197 |
| LSTM | 90 | 1.713 | 2.196 |

The LSTM with a 90-day window achieved the lowest test RMSE of 2.196°C.

## 5. Sequence Length and Ablation
GRU and LSTM improved slightly with longer windows. Removing dropout from the 30-day LSTM increased test RMSE from 2.202 to 2.221.

## 6. Vanishing Gradient Check
The oldest 30 days retained 0.2% gradient for RNN, 1.4% for GRU and 1.6% for LSTM.

## 7. Conclusion
Recurrent models performed better than the naive baseline and slightly better than MLP. Limitations include one city, one input variable and one random seed.

Future work includes adding humidity, pressure and day-of-year features and testing multiple seeds.
