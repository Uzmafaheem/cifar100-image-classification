# CIFAR-100 Image Classification — ANN vs CNN vs Deeper CNN

This project implements and compares three different neural network architectures—ANN, Basic CNN, and Deeper CNN—on the CIFAR-100 dataset.
It demonstrates how model depth, convolutional layers, and normalization significantly impact model performance on a challenging image dataset.

## 📌 Project Overview
 - The CIFAR-100 dataset contains:
         - 60,000 images (32×32 RGB)
         - 100 classes
         - 500 training images per class
- This project evaluates three models:
        - Artificial Neural Network (ANN) – fully connected, baseline model
        - Basic CNN – simple convolution-based model
        - Deeper CNN – deeper architecture with BatchNorm + Dropout

- The goal is to observe differences in accuracy, loss, generalization, and feature-learning ability.

## ⚙️ Model Architectures
###  1️⃣ ANN Model (Baseline)  
- Input flattened (32×32×3 → 3072)
- Dense layers only
- Loses spatial image information
- Acts as a baseline model

### 2️⃣ Basic CNN Model
- 2–3 convolution blocks
- MaxPooling + Dropout
-Learns basic textures and edges

### 3️⃣ Deeper CNN Model
- Multiple Conv2D layers with:
     - Batch Normalization
     - Dropout
     - MaxPooling
- Strong hierarchical feature extraction
- Best performing model

| **Aspect**              | **ANN**      | **Basic CNN**           | **Deeper CNN**                   |
| ----------------------- | ------------ | ----------------------- | -------------------------------- |
| **Test Loss**           | ~3.2         | ~2.3                    | ~1.4–1.5                         |
| **Test Accuracy**       | ~22%         | ~42%                    | ~58–60%                          |
| **Generalization**      | Poor         | Moderate                | Strong                           |
| **Spatial Feature Use** | ❌ None       | ✔️ Basic                | ✔️ Deep                          |
| **Overfitting**         | High         | Medium                  | Low                              |
| **Best Use Case**       | Not suitable | Small-scale image tasks | CIFAR-100 & complex vision tasks |


## 🧪 Training Details
### Training Configuration
- Epochs: up to 30 (EarlyStopping)
- Batch size: 64
- Loss: Sparse Categorical Crossentropy
- Optimizer: Adam
- Metrics: Accuracy

### Callbacks Used
- EarlyStopping
- Monitors validation loss
- Stops if no improvement for 5 epochs

### Restores best weights
- ModelCheckpoint
- Saves best weights for each model:
         - best_ann_model_weights.weights.h5
         - best_basic_cnn_model_weights.weights.h5
        - best_deeper_cnn_model_weights.weights.h5
## 🧠 Key Insights
- ANN performs poorly on images because it discards spatial structure.
- Basic CNN learns edges/textures but saturates early.
- Deeper CNN with BatchNorm + Dropout generalizes best.
- Depth + normalization greatly improves accuracy on CIFAR-100.

## 📜 Future Improvements
- Add data augmentation (RandomFlip, RandomCrop)
- Use ResNet or EfficientNet
- Apply learning rate scheduling
- Add Grad-CAM for model interpretability

## 🏆 Conclusion
- This project clearly demonstrates that CNN depth and regularization dramatically improve performance on CIFAR-100.
- The Deeper CNN model achieves the best accuracy and generalization, showcasing why deep architectures dominate modern computer vision tasks.

## 🧑‍💻 Author
Faheemunnisa Syeda
- 📧 Contact: [syedafaheem56@gmail.com]
- 🔗 GitHub: [https://github.com/syedafaheem7/]
