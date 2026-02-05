# Handwritten Digit Classification using CNN (PyTorch)

This project implements a **Convolutional Neural Network (CNN)** from scratch using **PyTorch** to classify handwritten digits from the **MNIST dataset**.

The model achieves high accuracy by leveraging convolutional layers for feature extraction and fully connected layers for classification.

---

## 🧠 Model Architecture

The CNN architecture consists of:

- Input: `1 × 28 × 28` grayscale images
- Convolutional Layer 1: `24` filters, `3×3` kernel
- Max Pooling Layer 1: `2×2`
- Convolutional Layer 2: `36` filters, `3×3` kernel
- Max Pooling Layer 2: `2×2`
- Flatten layer
- Fully Connected Layer: `900 → 128`
- Output Layer: `128 → 10` (digit classes 0–9)

This design allows the network to gradually extract spatial features while reducing dimensionality.

---

## 📊 Results

- **Training Accuracy:** ~99%
- **Test Accuracy:** **98.7%**

The model generalizes well on unseen test data.

---

## 🚀 Why CNN instead of Fully Connected Networks?

Unlike fully connected neural networks, CNNs:
- Preserve spatial information in images
- Use weight sharing to reduce parameters
- Are more robust to translation and noise
- Learn hierarchical features (edges → shapes → digits)

These properties make CNNs especially suitable for image-based tasks.

---

## 🛠️ Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib

---

## 📂 Project Structure

