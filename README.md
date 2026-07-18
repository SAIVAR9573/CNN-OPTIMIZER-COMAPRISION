
# 🧠 CNN Optimizer Performance Comparison: SGD vs Adam

A detailed analysis comparing **SGD** and **Adam** optimizers on **Convolutional Neural Networks (CNNs)** for image classification.  
This project demonstrates how optimizer selection influences training stability, accuracy, and convergence speed using a practical, experiment-based setup.

---

## 📘 Project Overview

This project compares the two most widely used optimizers:
- **SGD (Stochastic Gradient Descent)** with Momentum  
- **Adam (Adaptive Moment Estimation)**  

It follows a clear experimental pipeline — from data preparation to visualization — helping to understand the strengths and weaknesses of each optimizer in CNN training.

---


## 📁 Project Structure

```text
CNN-Optimizer-Comparison/
│
├── dataset/
│   └── sports/
│       ├── train/
│       │   ├── basketball/
│       │   ├── football/
│       │   ├── tennis/
│       │   ├── baseball/
│       │   └── volleyball/
│       │
│       ├── test/
│       │   ├── basketball/
│       │   ├── football/
│       │   ├── tennis/
│       │   ├── baseball/
│       │   └── volleyball/
│       │
│       └── valid/
│           ├── basketball/
│           ├── football/
│           ├── tennis/
│           ├── baseball/
│           └── volleyball/
│
├── notebooks/
│   └── cnn_optimizer_comparison.ipynb
│
├── results/
│   ├── accuracy_comparison.png
│   ├── loss_comparison.png
│   ├── confusion_matrix.png
│   └── optimizer_results.csv
│
├── models/
│   ├── cnn_adam.keras
│   └── cnn_sgd.keras
│
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```

## 🚀 Key Features

### 1️⃣ Unified Analysis Framework
- **Dataset Detection:** Works with any custom dataset (or CIFAR-10 by default)  
- **CNN Architecture:** Uses BatchNorm, Dropout, and ReLU layers  
- **Optimizer Comparison:** Trains CNNs with both SGD and Adam  
- **Visualization:** Produces detailed performance plots  

### 2️⃣ Metrics Computed
- Training and validation accuracy/loss  
- Total training time  
- Convergence behavior  
- Generalization and overfitting patterns  

---

## ⚙️ How to Run

### On Google Colab:
1. Upload your dataset ZIP (or skip to use CIFAR-10)  
2. Run all cells in **`cnn_optimizer_comparison.ipynb`**

### Or locally (Python script version):
```bash
python cnn_optimizer_comparison.py
```
# 📊 Key Findings

| Optimizer | Validation Accuracy | Training Time | Convergence |
|-----------|---------------------|---------------|-------------|
| **SGD** | Moderate (Slower) | Higher | Gradual |
| **Adam** | Higher | Faster | Stable |

## 📌 Summary

- ✅ Adam achieves faster convergence and higher accuracy.
- ✅ SGD performs well with tuned hyperparameters but converges more slowly.
- ✅ Adam is preferred for general-purpose and research applications, while SGD provides stable training when properly tuned.

---

# 🧠 Methodology

## 📂 Dataset Loading & Preprocessing

- Automatically extracts ZIP datasets.
- Detects class folders automatically.
- Applies image normalization.
- Performs data augmentation:
  - Rotation
  - Horizontal Flip
  - Zoom

## 🏗️ CNN Model Architecture

- Convolutional Layers
- Batch Normalization
- ReLU Activation
- MaxPooling Layers
- Dropout for Regularization
- Fully Connected Dense Layers
- Softmax Output Layer

## ⚙️ Training Configuration

| Parameter | Value |
|-----------|-------|
| Epochs | **5** |
| Batch Size | **32** |
| Validation Split | **20%** |

Both **SGD** and **Adam** optimizers are trained using the same CNN architecture and identical training configuration for a fair comparison.

## 📈 Evaluation

- Accuracy Comparison
- Loss Comparison
- Training Time Measurement
- CSV Result Generation

---

# 🖼️ Visualization Outputs

The notebook generates:

- 📈 Accuracy Comparison Curve
- 📉 Loss Comparison Curve
- 📊 Performance Comparison Chart
- 📄 Optimizer Results CSV

All generated files are saved inside the **results/** directory.

---

# 🧰 Technical Details

## Optimizers

### SGD
- Learning Rate: **0.01**
- Momentum: **0.9**

### Adam
- Learning Rate: **0.001**

## Dataset

- **Sports Classification Dataset** (Kaggle)
- Automatically organized into training, validation, and testing directories.

## Model Summary

- Input Shape: **64 × 64 × 3**
- Three Convolutional Blocks
- MaxPooling Layers
- Dropout Layers
- Dense Fully Connected Layers
- Softmax Output Layer

---

# 🎓 Educational Value

This project demonstrates:

- CNN image classification
- Optimizer comparison (SGD vs Adam)
- Performance evaluation
- Deep learning experimentation using TensorFlow/Keras
- Visualization of training metrics

---

# 🔮 Future Enhancements

- Add RMSProp, AdamW, and AdaGrad optimizers.
- Implement Learning Rate Scheduling.
- Integrate Transfer Learning models (ResNet, VGG16, EfficientNet).
- Evaluate on larger benchmark datasets.

---

# 🧾 Dependencies

- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

> **Note:** When using Google Colab, most dependencies are pre-installed.

---

# 🪪 License

This project is licensed under the **MIT License**.

You are free to **use, modify, and distribute** this project with proper attribution.
