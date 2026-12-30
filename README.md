# Plant Disease Detection Using CNN

## 1. Project Overview
This project uses Convolutional Neural Networks (CNN) to identify plant diseases from leaf images using deep learning.

The model classifies plant leaves into three categories:
- Healthy
- Powdery Leaves
- Rust

## 2. Objective
The main objective is to develop an image classification model that can automatically identify plant diseases from leaf images.

## 3. Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## 4. Dataset Information
- Image size: 225 × 225 pixels
- Number of classes: 3
- Classes: Healthy, Powdery Leaves, Rust

## 5. Model Architecture
A Convolutional Neural Network (CNN) is used for image classification.

The model learns visual patterns from leaf images to distinguish between healthy and diseased plants.

## 6. Project Workflow
1. Dataset loading
2. Image preprocessing
3. Data preparation
4. CNN model development
5. Model training
6. Model evaluation
7. Disease classification

## 7. Future Improvements
- Apply transfer learning using ResNet or EfficientNet.
- Improve model accuracy.
- Perform hyperparameter tuning.
- Develop a web application for plant disease detection.
- Evaluate the model on unseen images.

## 8. Author
B.Tech Computer Science and Engineering Student

## 9. Disclaimer
This project is developed for educational purposes.

## 10. Model Performance

The CNN model was trained for 5 epochs.

### Training Results

| Metric | Epoch 5 |
|---|---:|
| Training Accuracy | 94.18% |
| Validation Accuracy | 85.00% |
| Training Loss | 0.1910 |
| Validation Loss | 0.4015 |

### Observations

- The model achieved 94.18% training accuracy.
- Validation accuracy reached 85%.
- The difference between training and validation accuracy suggests possible overfitting.
- Further experimentation with data augmentation and regularization may improve generalization.

**Note:** These are training and validation results, not independent test-set results.
