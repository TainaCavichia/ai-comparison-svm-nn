# ai-comparison-svm-nn

A comparative study of two machine learning classification algorithms implemented from scratch using **Python, NumPy, and Pandas**.

Developed as part of an Artificial Intelligence course at Federal University of ABC in 2026, this project evaluates a Linear Support Vector Machine (SVM) and a Single-Layer Perceptron (SLP) on two classification tasks: handwritten digit recognition and spam detection.

## Algorithms

- **Linear SVM:** implemented using hinge loss and the One-vs-One (OvO) strategy for multiclass classification.
- **Single-Layer Perceptron (SLP):** implemented with a Softmax output layer, categorical cross-entropy loss, and backpropagation.

Both models use mini-batch gradient-based optimization and are implemented without machine learning frameworks.

## Datasets

- **MNIST:** handwritten digit classification using 784 pixel features and 10 classes.
- **Spam Detection:** binary classification using five numerical features to distinguish spam from non-spam messages.

Data preprocessing includes feature standardization based exclusively on training data. The spam dataset also uses undersampling to reduce class imbalance during training.

## Methodology

- Dataset split into training (64%), validation (16%), and test (20%) sets.
- Hyperparameter experiments involving the number of epochs and learning rate; SVM experiments also vary the regularization parameter (`C`).
- Model selection based on validation macro F1-score.
- Final evaluation using five random seeds, reporting mean and standard deviation.

**Evaluation metrics:** Accuracy, Precision, Recall, Macro F1-score, and execution time.

## Getting Started

Install the required dependencies:

```bash
pip install numpy pandas matplotlib jupyter
```

Clone the repository:

```bash
git clone https://github.com/TainaCavichia/ai-comparison-svm-nn.git
cd ai-comparison-svm-nn
```

Run the notebook:

```bash
jupyter notebook svm_vs_nn.ipynb
```

## Authors

- Tainá Cavichia Alves
- Lucas Davi Lorena Olinda
