# Neural Networks Repository

A collection of Jupyter notebooks demonstrating neural network concepts, architectures, and applications using TensorFlow/Keras.

## Notebooks Overview

### Root Notebooks

| Notebook | Topic | Dataset | Key Concepts |
|----------|-------|---------|--------------|
| **LSTM_NLP.ipynb** | Sentiment Analysis | IMDB Movie Reviews (50k) | LSTM, Tokenization, LIME explainability |
| **Lstm.ipynb** | Stock Price Prediction | AAPL (Yahoo Finance) | LSTM, Time Series, MinMaxScaler |
| **oilgas.ipynb** | Predictive Maintenance | Oil & Gas Pipeline Data | MLP, Classification, One-Hot Encoding |

### Exercícios (Educational Exercises)

| Notebook | Topic | Key Concepts |
|----------|-------|--------------|
| **exercicio01.ipynb** | Perceptron from Scratch | NumPy implementation, AND gate, Decision boundary visualization |
| **exercicio02.ipynb** | MLP on MNIST | TensorFlow/Keras, Flatten, Dense, RMSprop, Model saving/loading |
| **exercicio03.ipynb** | Iris Classification + SHAP | MLP, One-Hot Encoding, Confusion Matrix, SHAP explainability |
| **exercicio04.ipynb** | Stock Price Regression | BBAS3.SA (Yahoo Finance), Sliding window, MSE/MAE/R² metrics |
| **exercicio05.ipynb** | Function Approximation | Sine wave regression, tanh activation, MSE/MAE/R² evaluation |


## Key Concepts Covered

- **Architectures**: Perceptron, MLP, LSTM
- **Tasks**: Binary/Multi-class Classification, Regression, Time Series Forecasting
- **Preprocessing**: Tokenization, Padding, Scaling (MinMax, Standard), One-Hot Encoding, Sliding Windows
- **Training**: Early Stopping, Validation Splits, Callbacks, Optimizers (Adam, RMSprop)
- **Evaluation**: Accuracy, MSE, MAE, R², Confusion Matrix, Classification Report
- **Explainability**: LIME (NLP), SHAP (Tabular)
- **Deployment**: Model saving/loading (`.keras` format)

## Datasets Used

| Dataset | Source | Type | Size |
|---------|--------|------|------|
| IMDB Movie Reviews | Kaggle | NLP (Sentiment) | 50k reviews |
| MNIST | TensorFlow | Images (Digits) | 70k images |
| Iris | Scikit-learn | Tabular (Flowers) | 150 samples |
| AAPL Stock | Yahoo Finance | Time Series | ~1800 days |
| BBAS3.SA Stock | Yahoo Finance | Time Series | ~1000 days |
| Oil & Gas Pipeline | Kaggle | Tabular (Maintenance) | 1000 samples |
