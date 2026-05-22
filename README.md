# Neural-Networks-Project
# MNIST Digit Recognition

A Multilayer Perceptron (MLP) model built with PyTorch to recognize handwritten digits from the MNIST dataset. This project was developed as part of a Neural Networks course.

---

## 📌 Problem Description

The goal of this project is to classify handwritten digits (0–9) using a Multilayer Perceptron (MLP) trained on the MNIST dataset. The model takes a 28×28 grayscale image as input and predicts the corresponding digit.

---

## 📂 Dataset

- **Name:** MNIST Handwritten Digits
- **Source:** Built into PyTorch (`torchvision.datasets.MNIST`)
- **Link:** [http://yann.lecun.com/exdb/mnist/](http://yann.lecun.com/exdb/mnist/)
- **Training samples:** 60,000 images
- **Testing samples:** 10,000 images
- **Image size:** 28×28 pixels (grayscale)
- **Classes:** 10 (digits 0 through 9)

---

## 🏗️ Model Architecture

| Layer | Details |
|---|---|
| Input Layer | 784 neurons (28×28 flattened) |
| Hidden Layer | Configurable (128 or 256 neurons) |
| Output Layer | 10 neurons (one per class) |
| Activation | ReLU or Sigmoid |
| Loss Function | CrossEntropyLoss |
| Optimizer | Adam |

---

## 🧪 Experiments & Results

Two experiments were conducted by varying the activation function, number of neurons, and learning rate:

| Metric | Experiment 1 (ReLU) | Experiment 2 (Sigmoid) |
|---|---|---|
| Activation Function | ReLU | Sigmoid |
| Hidden Layers | 1 Layer (128) | 2 Layers (256, 128) |
| Learning Rate | 0.001 | 0.01 |
| Final Train Loss | 0.0199 | 0.1359 |
| Final Test Loss | 0.0831 | 0.1556 |
| Final Train Accuracy | 99.36% | 95.83% |
| Final Test Accuracy | **97.84%** | 95.21% |

### 🏆 Best Model: Experiment 1 (ReLU)
- Test Accuracy: **97.84%**
- Lower loss and faster convergence compared to Sigmoid

---

## 📊 Visualizations

Training vs Validation Loss and Accuracy curves are generated for both experiments.

![Comparison Curves](comparison_curves.png)
![Sample Predictions](sample_predictions.png)

---

## 🚀 How to Run

### Option 1: Google Colab (Recommended)
1. Open the notebook in Google Colab
2. Run all cells in order
3. The MNIST dataset will be downloaded automatically

### Option 2: Local Setup
```bash
# 1. Clone the repository
git clone https://github.com/NARUT06/MNIST-Digit-Recognition.git
cd MNIST-Digit-Recognition

# 2. Install requirements
pip install torch torchvision matplotlib numpy

# 3. Run the notebook
jupyter notebook mnist_project.ipynb
```

---

## 🌐 Web App (Gradio)

You can test the model interactively using the Gradio web app:

```bash
pip install gradio
python app.py
```

Then open the link in your browser and upload a handwritten digit image!

---

## 📁 Repository Structure

```
MNIST-Digit-Recognition/
│
├── mnist_project.ipynb      ← Main notebook (full code)
├── app.py                   ← Gradio web app
├── mnist_model.pth          ← Saved trained model
├── comparison_curves.png    ← Loss & Accuracy plots
├── sample_predictions.png   ← Sample predictions
└── README.md                ← This file
```

---

## 📦 Requirements

```
torch
torchvision
matplotlib
numpy
gradio
Pillow
```

---

## 👤 Author

**NARUT06**
GitHub: [https://github.com/NARUT06](https://github.com/NARUT06)

---

## 📝 Course

Neural Networks Course — MLP Project
