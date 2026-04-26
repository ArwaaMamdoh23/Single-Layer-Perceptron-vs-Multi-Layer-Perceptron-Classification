# Single Layer Perceptron vs Multi Layer Perceptron

## Overview
This project implements and compares two neural network architectures:
- Single Layer Perceptron (SLP)
- Multi Layer Perceptron (MLP)

Both models are trained on a synthetic binary classification dataset generated using sklearn.

---

## Dataset
- Generated using `make_classification`
- 1000 samples
- 20 features
- Binary classification problem

---

## Preprocessing
- Train/test split (80/20)
- Feature scaling using StandardScaler

---

## Models

### 1. Single Layer Perceptron (SLP)
- One dense layer
- Sigmoid activation
- Optimizer: Adam
- Loss: Binary Crossentropy

### 2. Multi Layer Perceptron (MLP)
- 3 hidden layers (64 → 32 → 16 neurons)
- ReLU activation
- Sigmoid output layer
- Optimizer: Adam
- Loss: Binary Crossentropy

---

## Evaluation
Both models are evaluated using accuracy on the test set.

---

## Results
- SLP Accuracy: ~baseline performance
- MLP Accuracy: higher due to deeper architecture and non-linearity

---

## Conclusion
MLP outperforms SLP because it can learn more complex patterns due to multiple hidden layers.
