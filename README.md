# Breast Cancer Classification using Deep Learning

## Project Overview

This project focuses on classifying breast cancer tumors as **Benign (B)** or **Malignant (M)** using an Artificial Neural Network (ANN) built with TensorFlow and Keras.

The model learns patterns from diagnostic features and predicts the corresponding diagnosis.

## Objective

To build a binary classification model using Deep Learning and evaluate its performance using different classification metrics.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras
- Google Colab

## Dataset

**Breast Cancer Wisconsin Diagnostic Dataset**

The dataset contains numerical features extracted from digitized images of breast mass samples.

Target variable:

| Diagnosis | Label |
|---|---:|
| Benign | 0 |
| Malignant | 1 |

## Project Workflow

1. Import required libraries.
2. Load and explore the dataset.
3. Handle missing or invalid values.
4. Encode diagnosis labels.
5. Split data into training, validation and testing sets.
6. Standardize numerical features using StandardScaler.
7. Build an Artificial Neural Network.
8. Train the model using TensorFlow and Keras.
9. Evaluate model performance.
10. Visualize training and validation loss.
11. Calculate ROC-AUC and other classification metrics.

## Neural Network Architecture

- Input layer: 30 features (dataset-dependent).
- Hidden layer 1: 4 neurons with Sigmoid activation.
- Hidden layer 2: 4 neurons with Sigmoid activation.
- Output layer: 1 neuron with Sigmoid activation.

**Optimizer:** Adam

**Loss Function:** Binary Crossentropy

**Task:** Binary Classification

## Model Evaluation

The model is evaluated using:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-Score
- ROC Curve
- ROC-AUC Score

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/Breast_Cancer_classification.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Breast_Cancer_classification
   ```

3. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib scikit-learn tensorflow
   ```

4. Open the notebook in Google Colab or Jupyter Notebook.

5. Run the notebook cells sequentially.

## Key Learnings

- Understanding Artificial Neural Networks.
- Data preprocessing and feature scaling.
- Training and validation of deep learning models.
- Binary classification.
- Model evaluation using ROC-AUC and classification metrics.
- Preventing data leakage during preprocessing.

## Conclusion

This project provided practical experience in building and evaluating an Artificial Neural Network for binary classification using TensorFlow and Keras.

**Note:** This project is developed for educational purposes only and is not intended for clinical diagnosis or medical decision-making.
