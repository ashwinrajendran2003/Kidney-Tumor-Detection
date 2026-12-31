# Kidney Tumor Detection Using Deep Learning
Deep learning-based kidney tumor classification using CNNs and medical CT scan images, with a Flask web application for image upload and prediction.

## Overview

Kidney Tumor Detection Using Deep Learning is a medical image classification project that uses Convolutional Neural Networks (CNNs) to identify potential kidney tumors from medical CT scan images.

The project aims to automate the image classification process by training a deep learning model to distinguish between normal kidney images and images containing tumors.

A Flask-based web application provides an interface where users can upload medical images and view the model's prediction.

## Problem Statement

Identifying kidney tumors through medical imaging requires careful examination of scan images. Manual analysis can be time-consuming and requires specialized medical expertise.

This project explores the application of deep learning and computer vision to automate kidney image classification and provide preliminary predictions that could support further medical evaluation.

## Project Objectives

- Develop a deep learning model for kidney tumor image classification.
- Apply image preprocessing techniques to prepare medical images for training.
- Train a CNN model to identify patterns associated with normal and tumor-affected kidney images.
- Evaluate model performance using classification metrics.
- Develop a web-based interface for image upload and prediction.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| TensorFlow / Keras | Deep learning model development and training |
| CNN | Medical image classification |
| OpenCV | Image preprocessing and manipulation |
| NumPy | Numerical computations and array operations |
| Pandas | Data handling |
| Matplotlib | Visualization and performance analysis |
| Flask | Web application backend |
| HTML / CSS | Web application interface |

## Dataset

The project documentation references a kidney CT scan image dataset containing approximately 8,400 images obtained from King Abdullah University Hospital (KAUH).

The dataset contains two primary categories:

- **Normal:** Kidney images without identified tumors.
- **Tumor:** Kidney images containing tumors.

The documented training workflow uses a 70:30 training and validation split.

Image augmentation techniques, including rotation, horizontal flipping and scaling, are described as part of the data preparation process.

**Note:** The original dataset is not included in this repository. Dataset access and redistribution are subject to the original provider's terms and permissions.

## Methodology

The project follows a deep learning-based image classification pipeline.

### 1. Dataset Collection

Collect labeled kidney CT scan images for normal and tumor categories.

### 2. Image Preprocessing

Prepare images for model training through preprocessing operations such as:

- Image resizing
- Color conversion
- Pixel normalization
- Data augmentation
- Dataset preparation

### 3. CNN Model Development

Develop a Convolutional Neural Network to extract relevant image features and classify kidney images.

The CNN architecture uses convolutional and max-pooling layers for feature extraction, followed by fully connected layers for classification.

### 4. Model Training

Train the classification model using the prepared dataset and evaluate its performance using training and validation data.

### 5. Model Evaluation

Evaluate the trained model using classification performance metrics, including:

- Accuracy
- Precision
- Recall
- Loss

### 6. Web Application Integration

Integrate the trained model with a Flask-based web application.

Users can upload an image through the interface and receive the model's classification output.

## Application Workflow

1. User opens the web application.
2. User uploads a kidney CT scan image.
3. The uploaded image is processed into the model's expected input format.
4. The trained CNN model generates a prediction.
5. The application displays the classification result.

**Prediction categories:**

- Tumor Found
- No Tumor Found

## Project Results

The documentation includes example outputs for both normal and tumor kidney images, along with screenshots of the web application.

The reported model performance varies across sections of the original project documentation. Therefore, verified test-set metrics will be added after reviewing the actual training code and evaluation results.

## Project Structure

```text
Kidney-Tumor-Detection/
│
├── app.py
├── model/
├── templates/
├── static/
├── notebooks/
├── screenshots/
├── requirements.txt
└── README.md
```

*The directory structure above represents the intended repository organization and should be adjusted to match the actual source code.*

## Installation and Setup

### Prerequisites

- Python 3.x
- pip
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/kidney-tumor-detection-using-deep-learning.git
```

### 2. Navigate to the project directory

```bash
cd kidney-tumor-detection-using-deep-learning
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python app.py
```

Open the local application in your browser at:

```text
http://127.0.0.1:5000/
```

*Installation instructions assume that the repository includes the required model files, application code and dependency configuration.*

## Future Enhancements

- Experiment with advanced CNN architectures and transfer learning.
- Improve model generalization through additional validation.
- Incorporate explainable AI techniques such as Grad-CAM.
- Explore kidney tumor localization and image segmentation.
- Improve the web application interface and prediction reporting.
- Evaluate performance on independent medical imaging datasets.

## Disclaimer

This project is developed for academic and educational purposes only.

The predictions generated by the model are experimental and must not be considered medical diagnoses. Clinical decisions should always be made by qualified healthcare professionals.

## Contributors

- R. Ashwin
- G. Siva Phanindra
- Y. Ayyappa Reddy

## Acknowledgements

We acknowledge the guidance and support provided by our project guide and department during the development of this academic project.

---

**Project:** Kidney Tumor Detection Using Deep Learning  
**Domain:** Deep Learning | Computer Vision | Medical Image Classification
