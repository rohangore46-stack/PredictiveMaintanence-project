# Convolutional Neural Network (CNN) for Image Classification

## 1. Project Overview

This project focuses on building and training a Convolutional Neural Network (CNN) to classify images using deep learning techniques.

The project uses the CIFAR-10 dataset and TensorFlow/Keras to recognize images belonging to 10 different categories.

It demonstrates how CNN layers automatically extract image features and classify images accurately.

## 2. Objective

The main objective of this project is to develop an image classification model using CNN.

The project includes:
- Designing a CNN architecture from scratch.
- Loading and preprocessing an image dataset.
- Applying data augmentation techniques.
- Training the model for at least 10 epochs.
- Implementing early stopping to prevent overfitting.
- Evaluating model performance using classification metrics.

## 3. Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- CIFAR-10 Dataset

## 4. Dataset Description

This project uses the CIFAR-10 public dataset.

CIFAR-10 contains 60,000 color images divided into 10 different classes.

Each image has a resolution of 32 × 32 pixels.

The 10 classes are:

1. Airplane
2. Automobile
3. Bird
4. Cat
5. Deer
6. Dog
7. Frog
8. Horse
9. Ship
10. Truck

The dataset is divided into training and testing data. A validation set is also created from the training data.

## 5. CNN Architecture

The CNN model is designed using the following layers:

| Layer | Description |
|---|---|
| Input Layer | Accepts 32 × 32 RGB images |
| Conv2D | 32 filters with ReLU activation |
| MaxPooling2D | Reduces image dimensions |
| BatchNormalization | Stabilizes training |
| Conv2D | 64 filters with ReLU activation |
| MaxPooling2D | Reduces image dimensions |
| BatchNormalization | Stabilizes training |
| Conv2D | 128 filters with ReLU activation |
| MaxPooling2D | Reduces image dimensions |
| Flatten | Converts features into a vector |
| Dense | 128 neurons with ReLU |
| Dropout | Reduces overfitting |
| Output Layer | 10 classes with Softmax |

## 6. Data Augmentation

Data augmentation is used to improve model generalization.

The following techniques are applied:

- Random horizontal flipping
- Random rotation
- Random zooming

These techniques create variations in training images and help the model learn better image features.

## 7. Model Training

The CNN model is trained using TensorFlow/Keras.

Training configuration:

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Batch Size: 64
- Maximum Epochs: 20
- Activation Function: ReLU
- Output Activation: Softmax
- Early Stopping: Enabled
- Learning Rate Reduction: Enabled

Early stopping monitors validation loss and stops training when the model stops improving. The best model weights are restored.

## 8. Project Structure

```text
CNN_Image_Classification/
│
├── models/
│   └── best_cifar10_cnn.keras
│
├── outputs/
│   ├── training_curves.png
│   ├── confusion_matrix.png
│   ├── classification_report.txt
│   └── test_metrics.json
│
├── train.py
├── predict.py
├── requirements.txt
├── README.md
└── .gitignore
```

The `models` and `outputs` files are generated after running the training program.

## 9. Installation and Setup

### Step 1: Install Python

Install Python 3.10 or newer.

### Step 2: Install Required Libraries

Open the terminal inside the project folder and execute:

```bash
pip install -r requirements.txt
```

### Step 3: Train the Model

Run the following command:

```bash
python train.py
```

The program automatically downloads the CIFAR-10 dataset and starts training.

### Step 4: Evaluate the Model

After training, the program generates:
- Training and validation accuracy graphs.
- Training and validation loss graphs.
- Classification report.
- Confusion matrix.
- Test accuracy and loss.

### Step 5: Predict an Image

Run the following command:

```bash
python predict.py image.jpg
```

Replace `image.jpg` with the path of your image.

The model displays the predicted class and confidence score.

## 10. Model Evaluation

The model is evaluated using the following metrics:

**Accuracy:** Measures the percentage of correctly classified images.

**Precision:** Measures how many images predicted for a class are actually correct.

**Recall:** Measures how many actual images of a class are correctly identified.

**F1-Score:** Represents the balance between precision and recall.

**Confusion Matrix:** Shows correct and incorrect predictions for each image class.

Actual evaluation results are generated after running the training program.

## 11. Real-World Applications

CNN-based image classification is used in many real-world applications:

- Medical image analysis
- Face recognition
- Self-driving vehicles
- Object detection
- Agricultural image classification
- Product recognition
- Security and surveillance

This project demonstrates the basic concepts used in practical computer vision systems. It is an educational project and is not intended for medical diagnosis.

## 12. Advantages

- Automatically extracts image features.
- Reduces manual feature engineering.
- Uses data augmentation to improve generalization.
- Uses dropout to reduce overfitting.
- Provides multiple performance evaluation metrics.
- Can be extended to larger image datasets.

## 13. Conclusion

In this project, I successfully developed a Convolutional Neural Network using TensorFlow and the CIFAR-10 dataset for image classification.

I learned how to build convolutional layers, apply pooling operations, use data augmentation, train a deep learning model, and evaluate its performance using precision, recall, F1-score, and a confusion matrix.

This project improved my understanding of deep learning and computer vision and provided practical experience in building an image classification model.

---

**Project Title:** Build a Convolutional Neural Network for Image Classification

**Programming Language:** Python

**Deep Learning Framework:** TensorFlow / Keras

**Dataset:** CIFAR-10

**Project Type:** Deep Learning / Computer Vision
