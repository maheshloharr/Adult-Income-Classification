
# Adult Income Classification Using Deep Learning (ANN)

## Project Overview

This project focuses on predicting whether an individual's annual income exceeds $50K using an Artificial Neural Network (ANN). It uses the Adult Census Income dataset from the UCI Machine Learning Repository.

The main objective is to understand and compare different ANN configurations, including activation functions, weight initializers, loss functions, batch normalization, and optimizers.


[**Project Explanation Vedio**](https://archive.ics.uci.edu/dataset/2/adult)


## Dataset

- **Dataset:** Adult Census Income Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/2/adult)
- **Target Variable:** Income
- **Classification Type:** Binary Classification

### Target Classes

| Class | Description |
|---|---|
| 0 | Income <=50K |
| 1 | Income >50K |

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- TensorFlow
- Keras
- Scikit-learn
- Keras Tuner

## Project Structure

```text
Adult-Income-Classification/
│
├── DL_PR2 (1).ipynb
├── adult.csv
├── requirements.txt
├── README.md
└── plots/
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/maheshloharr/Adult-Income-Classification.git
```

### 2. Navigate to the Project Directory

```bash
cd Adult-Income-Classification
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `DL_PR2 (1).ipynb` and execute the cells.

## Project Workflow

### 1. Data Loading and Exploration

- Load the Adult Census Income dataset.
- Explore dataset dimensions, columns, and data types.
- Analyze the target variable distribution.

### 2. Data Preprocessing

- Remove unnecessary whitespace.
- Replace missing-value indicators (`?`) with NaN.
- Handle missing values by dropping incomplete rows.
- Remove unnecessary columns such as `fnlwgt` and `education`, if present.
- Encode the target variable.
- Apply one-hot encoding to categorical features.
- Split the dataset into training and testing sets using stratification.
- Apply standardization to numerical features.

### 3. Baseline ANN Model

Build a baseline neural network with:

- Input layer
- Hidden layer: 128 neurons
- Hidden layer: 64 neurons
- Output layer: 1 neuron
- Hidden activation: ReLU
- Output activation: Sigmoid
- Loss function: Binary Cross-Entropy
- Optimizer: Adam

### 4. Activation Function Experiments

Compare different activation functions:

- ReLU
- Tanh
- Sigmoid
- ELU

Analyze their impact on model performance and training behavior.

### 5. Weight Initialization Experiments

Compare the following initialization methods:

- Glorot Uniform
- Glorot Normal
- He Uniform
- He Normal
- Zeros

### 6. Loss Function Experiments

Evaluate different loss functions:

- Binary Cross-Entropy
- Mean Squared Error (MSE)
- Class-Weighted Binary Cross-Entropy
- Focal Loss

### 7. Batch Normalization

- Compare models with and without Batch Normalization.
- Experiment with Batch Normalization placement.
- Analyze the learned gamma and beta parameters.

### 8. Optimizer Experiments

Compare different optimizers:

- SGD
- SGD with Momentum
- RMSprop
- Adam
- Adam with explicitly configured parameters

Also investigate learning-rate sensitivity.

### 9. Final ANN Model

The final model configuration uses:

| Parameter | Configuration |
|---|---|
| Hidden Layers | 128, 64 |
| Activation Function | ReLU |
| Weight Initializer | He Normal |
| Batch Normalization | Enabled |
| Optimizer | Adam |
| Loss Function | Binary Cross-Entropy |
| Epochs | 80 |
| Batch Size | 64 |

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

These metrics help evaluate classification performance, particularly for the minority income class (`>50K`).

## Dataset Class Imbalance

The dataset contains more individuals earning `<=50K` than individuals earning `>50K`.

Therefore, accuracy alone may not provide a complete picture of model performance. Precision, recall, F1-score, and ROC-AUC are also considered.

## Learning Resources

### Neural Network Explanation Video

[But what is a Neural Network? - 3Blue1Brown](https://www.youtube.com/watch?v=aircAruvnKk)

This video provides a general introduction to neural networks and explains their fundamental working concepts.

## Author

**Mahesh Lohar**

- GitHub: [maheshloharr](https://github.com/maheshloharr)

## Conclusion

This project demonstrates how Artificial Neural Networks can be applied to a binary classification problem. It explores multiple ANN design choices and compares their effects on model training and evaluation.

The experiments provide practical understanding of activation functions, weight initialization, loss functions, batch normalization, and optimization techniques.
