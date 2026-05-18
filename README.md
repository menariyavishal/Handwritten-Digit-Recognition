# Handwritten Digit Recognition

A comprehensive case study for recognizing handwritten digits (MNIST) using different machine learning models and neural network architectures, implemented in Python using PyTorch, scikit-learn, and OpenCV. 

## Features

- **Dataset:** Uses the classic MNIST dataset (70,000 grayscale images, 28x28 pixels, 10 classes: 0-9)
- **Models Implemented:**
  - Improved Convolutional Neural Network (CNN)
  - Simple Feed-Forward Neural Network (NN)
  - Support Vector Machine (SVM) with PCA
  - Random Forest Classifier
- **Training & Evaluation:**
  - Train/test split with reproducibility
  - Augmentation (affine transforms) for robust CNN training
  - LR scheduling (cosine annealing)
  - Validation and early stopping support
  - Comparison of model test accuracies
  - Prints precision, recall, F1-score
- **Visualization:**
  - Digit class distribution
  - Correlation matrix (per-class average pixel patterns)
  - F1-scores and recall by class (CNN)
  - Confusion matrix
  - Comparison bar chart of all model test accuracies
- **Interactive Demo:**
  - Real-time digit drawing and recognition using OpenCV (see notebook code for local instructions)
  - In Colab: Simulates real-time prediction on example MNIST digits

## Usage

1. **Install dependencies:**
   Colab users: Run the notebook directly; dependencies install automatically.
   Locally:
   ```bash
   pip install torch torchvision scikit-learn matplotlib seaborn opencv-python
   ```

2. **Run the notebook:**
   Open `Handwritten_Digit_Recognition.ipynb` in Jupyter/Colab and follow the steps:
   - Downloads and prepares the MNIST data
   - Trains models (CNN, NN, SVM+PCA, Random Forest)
   - Outputs final performance metrics
   - Plots evaluation graphs
   - (Locally) Use your mouse to draw digits and see predictions live (requires OpenCV GUI)

## Results

Typical test set accuracies (best/most recent run):

| Model            | Test Accuracy |
|------------------|--------------|
| Improved CNN     | 99.63%       |
| Simple NN        | 99.12%       |
| SVM (RBF + PCA)  | 97.44%       |
| Random Forest    | 96.83%       |

CNN also achieves near-perfect precision, recall, and F1 across all classes.

## Interactive Demo

**Colab:**
- The notebook simulates drawing by predicting labels on actual MNIST test samples.
- For a true live drawing experience, run the `recognize_drawn_canvas()` function locally (see cell under '6. Real‑time Digit Recognition using OpenCV and Drawing Canvas').

**Locally:**
- Launch the script/notebook on your desktop with OpenCV installed.
- Draw any digit using your mouse on the pop-up canvas.
- Press `c` to predict, `r` to reset, `q` to quit.

## File List

- `Handwritten_Digit_Recognition.ipynb`: Full notebook (code, explanations, graphs, interactive demo)
- `README.md`: This file

## References
- MNIST: http://yann.lecun.com/exdb/mnist/
- PyTorch: https://pytorch.org/
- scikit-learn: https://scikit-learn.org/
- OpenCV: https://opencv.org/

---
Author: [Vishal Menariya](https://github.com/menariyavishal)
