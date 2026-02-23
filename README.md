# 🧠 MNIST Digit Classification using Categorical Cross-Entropy (PyTorch)

This project implements handwritten digit classification on the MNIST dataset using PyTorch.

The main goal of this project was to deeply understand **Categorical Cross-Entropy (CCE)** and how it differs between TensorFlow and PyTorch.

---

## 📌 Project Overview

- Dataset: MNIST (28x28 grayscale digit images)
- Framework: PyTorch
- Model Type: Fully Connected Neural Network
- Loss Function: CrossEntropyLoss (Categorical Cross-Entropy)
- Optimizer: Adam
- Accuracy Achieved:
  - Training Accuracy: 99.28%
  - Test Accuracy: ~97–98%

---

## 🏗 Model Architecture


⚠️ Note:
- No Softmax layer is used in the model.
- PyTorch's `CrossEntropyLoss()` automatically applies `LogSoftmax + NLLLoss`.

---

## 📚 What I Learned

### 1️⃣ Categorical Cross-Entropy (CCE)

CCE is used for multi-class classification problems.  
It compares the predicted probability distribution with the true class label and penalizes incorrect predictions.

---

### 2️⃣ TensorFlow vs PyTorch Difference

| TensorFlow | PyTorch |
|------------|----------|
| Requires one-hot labels | Uses integer labels |
| Explicit Softmax layer | No Softmax in model |
| CategoricalCrossentropy() | CrossEntropyLoss() |
| Softmax applied manually | Softmax included internally |

---

### 3️⃣ Important Insight

In PyTorch:





Therefore:
- ❌ Do NOT use Softmax in the model during training
- ❌ Do NOT one-hot encode labels
- ✅ Use raw logits as output

---

## 📊 Results

- The model converges quickly within 10 epochs.
- Achieved high training accuracy (~99%).
- Generalizes well on test data (~97–98%).

---

## 🚀 How to Run

1. Clone the repository:


Therefore:
- ❌ Do NOT use Softmax in the model during training
- ❌ Do NOT one-hot encode labels
- ✅ Use raw logits as output

---

## 📊 Results

- The model converges quickly within 10 epochs.
- Achieved high training accuracy (~99%).
- Generalizes well on test data (~97–98%).

---

## 🚀 How to Run

1. Clone the repository:


3. Run the notebook or script.

---

## 🔍 Example Prediction

The project includes a function to:
- Display a test image
- Show predicted probabilities (Softmax)
- Print predicted class

This helps visualize how the model makes decisions.

---

## 🎯 Future Improvements

- Add CNN version
- Add Dropout regularization
- Compare BCE vs CCE experimentally
- Add training loss & accuracy plots
- Deploy as a small web app

---

## 📎 Motivation

This project was built to strengthen my understanding of:
- Multi-class classification
- Loss functions
- Softmax
- Neural network training in PyTorch

---

⭐ If you found this useful, feel free to star the repository.

