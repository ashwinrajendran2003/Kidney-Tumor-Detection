🩺 KIDNEY TUMOR DETECTION USING DEEP LEARNING
1. PROJECT OVERVIEW

Kidney Tumor Detection Using Deep Learning is a medical image classification project developed using Convolutional Neural Networks (CNNs) to identify potential kidney tumors from medical CT scan images.

The main objective of this project is to automate the kidney image classification process by training a deep learning model to distinguish between:

Normal: Kidney images without identified tumors.
Tumor: Kidney images containing tumors.

A Flask-based web application is developed to provide a user-friendly interface where users can upload kidney CT scan images and view the model's prediction.

2. PROBLEM STATEMENT

Identifying kidney tumors through medical imaging requires careful examination of CT scan images. Manual analysis can be time-consuming and requires specialized medical expertise.

This project explores the application of Deep Learning and Computer Vision to automate kidney image classification and provide preliminary predictions that could support further medical evaluation.

3. PROJECT OBJECTIVES

The primary objectives of this project are:

To develop a deep learning model for kidney tumor image classification.
To apply image preprocessing techniques to prepare medical images for training.
To train a CNN model to identify patterns associated with normal and tumor-affected kidney images.
To evaluate model performance using classification metrics.
To develop a web-based interface for image upload and prediction.
4. TECHNOLOGIES AND TOOLS USED

The following technologies and tools are used in this project:

Technology	Purpose
Python	Programming Language
TensorFlow / Keras	Deep Learning Framework
CNN	Image Classification
OpenCV	Image Processing
NumPy	Numerical Computation
Pandas	Data Handling
Matplotlib	Data Visualization
Flask	Web Application Framework
HTML	Web Page Structure
CSS	Web Page Styling
5. DATASET DESCRIPTION

The project documentation references a kidney CT scan image dataset containing approximately 8,400 images obtained from King Abdullah University Hospital (KAUH).

The dataset is divided into two primary categories:

Dataset Category	Description
Normal	Kidney images without identified tumors
Tumor	Kidney images containing tumors
5.1 DATASET PREPROCESSING

The following preprocessing techniques are described in the project workflow:

Image resizing.
Color conversion.
Pixel normalization.
Data augmentation.
Image scaling.
Rotation and horizontal flipping.
5.2 DATASET SPLITTING

The documented training workflow uses the following split:

Dataset	Percentage
Training Dataset	70%
Validation Dataset	30%
Total	100%
6. METHODOLOGY

The project follows a deep learning-based image classification pipeline consisting of the following stages.

6.1 DATASET COLLECTION

Collect labeled kidney CT scan images belonging to the Normal and Tumor categories.

6.2 IMAGE PREPROCESSING

Prepare the collected images for model training through:

Image resizing.
Color conversion.
Pixel normalization.
Data augmentation.
Dataset preparation.
6.3 CNN MODEL DEVELOPMENT

Develop a Convolutional Neural Network (CNN) to extract relevant image features and classify kidney images.

The CNN architecture uses:

Convolutional layers for feature extraction.
Max-pooling layers for dimensionality reduction.
Fully connected layers for classification.
An output layer for predicting the image category.
6.4 MODEL TRAINING

Train the CNN classification model using the prepared dataset.

The model learns image patterns associated with normal kidney images and tumor-affected kidney images through the training process.

6.5 MODEL EVALUATION

Evaluate the trained model using the following performance metrics:

Accuracy
Precision
Recall
Loss
6.6 WEB APPLICATION INTEGRATION

Integrate the trained CNN model into a Flask-based web application.

The application allows users to:

Upload kidney CT scan images.
Process uploaded images.
Generate predictions using the trained model.
View the classification results through the web interface.
7. APPLICATION WORKFLOW

The application follows the workflow below:

User opens the Flask-based web application.
User uploads a kidney CT scan image.
The uploaded image is preprocessed into the model's expected input format.
The trained CNN model analyzes the image.
The model generates a classification prediction.
The application displays the prediction result.
8. PREDICTION CATEGORIES

The model is designed to classify uploaded images into the following categories:

Prediction Output	Description
🔴 Tumor Found	The model predicts the presence of a tumor.
🟢 No Tumor Found	The model predicts a normal kidney image.
9. PROJECT RESULTS

The project documentation includes example outputs for both normal and tumor kidney images, along with screenshots of the web application.

The reported model performance varies across sections of the original project documentation. Therefore, verified test-set performance metrics will be added after reviewing the actual training code and evaluation results.

9.1 PERFORMANCE EVALUATION

The following metrics are considered for evaluating the model:

Metric	Description
Accuracy	Measures the overall correctness of predictions.
Precision	Measures the proportion of positive predictions that are correct.
Recall	Measures the proportion of actual positive cases identified.
Loss	Measures the model's prediction error during training and evaluation.
10. INSTALLATION AND SETUP
10.1 PREREQUISITES

Ensure that the following software and tools are installed:

Python 3.x
pip (Python Package Manager)
Git
Visual Studio Code
10.2 CLONE THE REPOSITORY

Open the terminal and execute:

bash
git clone https://github.com/ashwinrajendran2003/Kidney-Tumor-Detection.git

10.3 NAVIGATE TO THE PROJECT DIRECTORY
bash
cd Kidney-Tumor-Detection

10.4 INSTALL REQUIRED DEPENDENCIES
bash
pip install -r requirements.txt

10.5 RUN THE FLASK APPLICATION
bash
python app.py


Note: The application entry-point filename and dependency file should match the actual project files.

11. FUTURE ENHANCEMENTS

The following improvements can be explored in future versions:

Experiment with advanced CNN architectures and transfer learning.
Improve model generalization through additional validation.
Incorporate Explainable AI techniques such as Grad-CAM.
Explore kidney tumor localization and image segmentation.
Improve the web application interface and prediction reporting.
Evaluate model performance on independent medical imaging datasets.
12. DISCLAIMER

This project is developed for academic and educational purposes only.

The predictions generated by the model are experimental and must not be considered medical diagnoses.

Clinical decisions should always be made by qualified healthcare professionals.

13. PROJECT CONTRIBUTORS

The project was developed with contributions from:

Shiva Phanindra
Ayyappa Reddy
14. ACKNOWLEDGEMENTS

We acknowledge the guidance and support provided by our project guide and department during the development of this academic project.

PROJECT INFORMATION
Category	Details
Project Title	Kidney Tumor Detection Using Deep Learning
Domain	Deep Learning
Subdomain	Computer Vision
Application	Medical Image Classification
Framework	TensorFlow / Keras and Flask
Repository	Kidney-Tumor-Detection

Developed for Academic and Educational Purposes.
