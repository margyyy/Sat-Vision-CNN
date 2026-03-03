# EuroSAT Land Use Classification

A lightweight custom **Convolutional Neural Network (CNN)** built in TensorFlow to classify satellite imagery into **10 land-use categories** with high accuracy.

---

## Dataset

The model is trained on the [EuroSAT dataset](https://www.kaggle.com/datasets/apollo2506/eurosat-dataset), consisting of **27,000 multispectral satellite images** across 10 land-use classes.

---

## Model Highlights

Designed for **efficiency over complexity**:

| Feature | Details |
|---|---|
| **Architecture** | Sequential CNN with Global Average Pooling (GAP) |
| **Parameters** | 397,526 trainable parameters |
| **Regularization** | Data Augmentation (rotation, zoom, flips) + Dropout (0.5) |

---

## Results

Trained for **200 epochs**, the model achieved:

- **Validation Accuracy:** 95.59% *(Epoch 185)*
- **Validation Loss:** 0.1526 *(Epoch 138)*
- **Generalization gap:** ~1% between training and validation accuracy

---

## Project Structure

```
├── EUROSATv1.ipynb       # Full training pipeline (download → evaluation)
├── EuroSAT-V1.keras      # Saved trained model
└── EuroSAT-Report.pdf    # Detailed technical analysis
```


