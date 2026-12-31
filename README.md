🩺 Kidney Tumor Detection Using Deep Learning
📌 Overview

Kidney Tumor Detection Using Deep Learning is a medical image classification project that uses Convolutional Neural Networks (CNNs) to identify potential kidney tumors from medical CT scan images.

The project aims to automate the image classification process by training a deep learning model to distinguish between normal kidney images and images containing tumors.

A Flask-based web application provides an interface where users can upload medical images and view the model's prediction.

🎯 Problem Statement

Identifying kidney tumors through medical imaging requires careful examination of scan images. Manual analysis can be time-consuming and requires specialized medical expertise.

This project explores the application of deep learning and computer vision to automate kidney image classification and provide preliminary predictions that could support further medical evaluation.

🎯 Project Objectives
Develop a deep learning model for kidney tumor image classification.
Apply image preprocessing techniques to prepare medical images for training.
Train a CNN model to identify patterns associated with normal and tumor-affected kidney images.
Evaluate model performance using classification metrics.
Develop a web-based interface for image upload and prediction.
🛠️ Technologies Used
Technology	Purpose
Python	Programming Language
TensorFlow / Keras	Deep Learning Framework
CNN	Image Classification
OpenCV	Image Processing
NumPy	Numerical Computation
Pandas	Data Handling
Matplotlib	Data Visualization
Flask	Web Application Framework
HTML / CSS	Frontend Development
📂 Dataset

The project documentation references a kidney CT scan image dataset containing approximately 8,400 images obtained from King Abdullah University Hospital (KAUH).

The dataset contains two primary categories:

Category	Description
Normal	Kidney images without identified tumors
Tumor	Kidney images containing tumors
Dataset Preparation
Training and validation split: 70:30.
Image resizing and normalization.
Data augmentation techniques.
Rotation and horizontal flipping.
Image scaling.
⚙️ Methodology

The project follows a deep learning-based image classification pipeline.

1. Dataset Collection

Collect labeled kidney CT scan images for normal and tumor categories.

2. Image Preprocessing

Prepare images for model training through:

Image resizing.
Color conversion.
Pixel normalization.
Data augmentation.
Dataset preparation.
3. CNN Model Development

Develop a Convolutional Neural Network to extract relevant image features and classify kidney images.

The CNN architecture uses convolutional and max-pooling layers for feature extraction, followed by fully connected layers for classification.

4. Model Training

Train the classification model using the prepared dataset and evaluate its performance using training and validation data.

5. Model Evaluation

Evaluate the trained model using classification performance metrics:

Accuracy
Precision
Recall
Loss
6. Web Application Integration

Integrate the trained model with a Flask-based web application.

Users can upload an image through the interface and receive the model's classification output.

🔄 Application Workflow
User opens the web application.
User uploads a kidney CT scan image.
The uploaded image is processed into the model's expected input format.
The trained CNN model generates a prediction.
The application displays the classification result.
🔍 Prediction Categories
Prediction	Description
🔴 Tumor Found	The model predicts the presence of a tumor.
🟢 No Tumor Found	The model predicts a normal kidney image.
📊 Project Results

The documentation includes example outputs for both normal and tumor kidney images, along with screenshots of the web application.

The reported model performance varies across sections of the original project documentation. Therefore, verified test-set metrics will be added after reviewing the actual training code and evaluation results.

💻 Installation and Setup
Prerequisites

Make sure the following software is installed:

Python 3.x
pip
Git
Steps to Run the Project

1. Clone the repository

bash
git clone https://github.com/ashwinrajendran2003/Kidney-Tumor-Detection.git


2. Navigate to the project directory

bash
cd Kidney-Tumor-Detection


3. Install the required dependencies

bash
pip install -r requirements.txt


4. Run the Flask application

bash
python app.py


Note: Adjust the application entry-point command if your Flask file has a different name.

🚀 Future Enhancements
Experiment with advanced CNN architectures and transfer learning.
Improve model generalization through additional validation.
Incorporate explainable AI techniques such as Grad-CAM.
Explore kidney tumor localization and image segmentation.
Improve the web application interface and prediction reporting.
Evaluate performance on independent medical imaging datasets.
⚠️ Disclaimer

This project is developed for academic and educational purposes only.

The predictions generated by the model are experimental and must not be considered medical diagnoses. Clinical decisions should always be made by qualified healthcare professionals.

👨‍💻 Contributors
Shiva Phanindra
Ayyappa Reddy
🙏 Acknowledgements

We acknowledge the guidance and support provided by our project guide and department during the development of this academic project.

Project: Kidney Tumor Detection Using Deep Learning

Domain: Deep Learning | Computer Vision | Medical Image Classification
