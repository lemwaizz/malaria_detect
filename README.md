# Malaria Cell Classification using Convolutional Neural Networks

## Overview

This repository presents experiments on automated malaria diagnosis from microscopic blood smear images using deep learning. Three models were evaluated:

1. A **baseline CNN**
2. An **advanced convolutional neural network**
3. A **MobileNet-based transfer learning model**

The goal was to accurately classify cells as **parasitized** or **uninfected**, with an emphasis on robust performance and clinical relevance.

---

## Models

### 1. Baseline CNN

The baseline convolutional neural network provided a strong reference model, demonstrating reliable performance and serving as a benchmark for comparison against more complex architectures.

### 2. Advanced CNN (Proposed Model)

The advanced CNN architecture was designed to improve representational capacity and generalization.

**Architecture highlights:**

* Five convolutional blocks
* Filters increased progressively from **32 → 512**
* Batch normalization after convolutional layers
* Progressive dropout rates from **0.2 to 0.4**
* Three fully connected (dense) layers
* Total parameters: **5,935,426**

**Training setup:**

* Optimizer: **Adam**
* Loss function: **Categorical cross-entropy**
* Extensive data augmentation
* Training duration: **10 epochs**

### 3. MobileNet Transfer Learning Model

A pre-trained MobileNet model was evaluated using transfer learning and limited fine-tuning. Despite its efficiency, the model did not converge robustly within 10 epochs and underperformed compared to the CNN-based approaches.

---

## Performance

### Overall Metrics (Advanced CNN)

* **Test Accuracy:** 93.09%
* **Precision:** 0.9346
* **Recall:** 0.9318
* **F1-score:** 0.9316
* **ROC-AUC:** 0.98 (both classes)

These results indicate strong discriminative ability and well-balanced performance.

### Per-Class Results

| Class       | Precision | Recall | Correctly Classified |
| ----------- | --------- | ------ | -------------------- |
| Parasitized | 97%       | 89%    | 2,455                |
| Uninfected  | 90%       | 97%    | 2,679                |

**Error analysis:**

* False positives: **76**
* False negatives: **300**

The model shows a **slight conservative bias** toward identifying uninfected cells, prioritizing specificity over sensitivity. This behavior reduces false alarms but may miss some infected cases, an important consideration for clinical deployment.

---

## Comparative Findings

* The **baseline CNN** demonstrated robust and stable performance.
* The **advanced CNN** achieved a noticeable improvement in accuracy and overall metrics.
* The **MobileNet transfer model** was not robust within the limited training budget and did not outperform the CNN architectures.

---

## Key Takeaways

* Increasing architectural depth and filter capacity improved classification performance.
* Data augmentation and regularization (batch normalization and dropout) were critical for generalization.
* While transfer learning is promising, sufficient fine-tuning and training time are necessary for robustness in medical imaging tasks.

---

## Future Work

* Increase recall for parasitized cells to improve sensitivity
* Explore longer training schedules and deeper fine-tuning for transfer models
* Investigate class-weighted loss functions to address conservative bias
* Evaluate model performance in real-world clinical settings

---

## License

This project is intended for research and educational purposes.

