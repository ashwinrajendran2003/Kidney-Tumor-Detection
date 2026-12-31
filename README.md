
# Kidney Tumor Detection Using Deep Learning

### Deep Learning-Based Medical Image Classification Using Convolutional Neural Networks (CNNs)

---

## 1. Project Overview

**Kidney Tumor Detection Using Deep Learning** is a medical image classification project that uses **Convolutional Neural Networks (CNNs)** to identify potential kidney tumors from medical CT scan images.

The primary objective is to automate the image classification process by training a deep learning model to distinguish between normal kidney images and images containing tumors.

A **Flask-based web application** provides a user-friendly interface where users can upload medical images and view the model's predictions.

### Key Features

- Automated kidney image classification using deep learning.
- CNN-based image feature extraction and classification.
- Medical image preprocessing and augmentation.
- Flask-based web application for image uploading.
- Prediction results displayed through a web interface.

---

## 2. Problem Statement

Identifying kidney tumors through medical imaging requires careful examination of CT scan images. Manual analysis can be time-consuming and requires specialized medical expertise.

This project explores the application of **Deep Learning and Computer Vision** to automate kidney image classification and provide preliminary predictions that could support further medical evaluation.

---

## 3. Project Objectives

The primary objectives of this project are:

- To develop a deep learning model for kidney tumor image classification.
- To apply image preprocessing techniques to prepare medical images for training.
- To train a CNN model to identify patterns associated with normal and tumor-affected kidney images.
- To evaluate model performance using classification metrics.
- To develop a web-based interface for image uploading and prediction.
- To integrate the trained deep learning model with a Flask application.

---

## 4. Technologies and Tools Used

The following technologies and tools are used in this project:

| Technology | Purpose |
|:---|:---|
| Python | Programming Language |
| TensorFlow | Deep Learning Framework |
| Keras | Neural Network Development |
| CNN | Image Classification |
| OpenCV | Image Processing |
| NumPy | Numerical Computation |
| Pandas | Data Handling |
| Matplotlib | Data Visualization |
| Flask | Web Application Framework |
| HTML | Frontend Structure |
| CSS | Frontend Styling |

---

## 5. Dataset Description

The project documentation references a kidney CT scan image dataset containing approximately **8,400 images** obtained from **King Abdullah University Hospital (KAUH)**.

The dataset contains two primary categories:

### 5.1 Dataset Categories

| Category | Description |
|:---|:---|
| **Normal** | Kidney images without identified tumors. |
| **Tumor** | Kidney images containing tumors. |

### 5.2 Dataset Splitting

The documented training workflow uses a 70:30 training and validation split.

| Dataset Type | Percentage |
|:---|---:|
| Training Dataset | 70% |
| Validation Dataset | 30% |
| **Total** | **100%** |

### 5.3 Image Preprocessing Techniques

The following preprocessing techniques are described in the project workflow:

- Image resizing.
- Color conversion.
- Pixel normalization.
- Data augmentation.
- Image scaling.
- Rotation.
- Horizontal flipping.

---

## 6. Methodology

The project follows a deep learning-based image classification pipeline consisting of the following stages.

### 6.1 Dataset Collection

Collect labeled kidney CT scan images belonging to the Normal and Tumor categories.

### 6.2 Image Preprocessing

Prepare the collected images for model training through various preprocessing operations:

- Image resizing.
- Color conversion.
- Pixel normalization.
- Data augmentation.
- Dataset preparation.

### 6.3 CNN Model Development

Develop a **Convolutional Neural Network (CNN)** to extract relevant image features and classify kidney images.

The CNN architecture uses the following components:

| Component | Function |
|:---|:---|
| **Convolutional Layers** | Extract important features from medical images. |
| **Max-Pooling Layers** | Reduce feature map dimensions. |
| **Fully Connected Layers** | Perform classification using extracted features. |
| **Output Layer** | Generate the final classification prediction. |

### 6.4 Model Training

Train the classification model using the prepared dataset.

During training, the CNN model learns image patterns associated with normal kidney images and tumor-affected kidney images.

### 6.5 Model Evaluation

Evaluate the trained model using the following classification performance metrics:

- Accuracy
- Precision
- Recall
- Loss

### 6.6 Web Application Integration

Integrate the trained CNN model into a **Flask-based web application**.

The application allows users to:

- Upload kidney CT scan images.
- Process uploaded images.
- Generate predictions using the trained model.
- View classification results through the web interface.

---

## 7. Application Workflow

The application follows the workflow below:

1. User opens the Flask-based web application.
2. User uploads a kidney CT scan image.
3. The uploaded image is preprocessed into the model's expected input format.
4. The trained CNN model analyzes the uploaded image.
5. The model generates a classification prediction.
6. The application displays the prediction result.

### Prediction Process

```text
          User
            |
            v
    Open Web Application
            |
            v
     Upload Kidney Image
            |
            v
     Image Preprocessing
            |
            v
      Trained CNN Model
            |
            v
       Image Prediction
            |
            v
      Display Prediction
```

---

## 8. Prediction Categories

The model is designed to classify uploaded kidney images into two categories:

| Prediction Output | Description |
|:---|:---|
| **Tumor Found** | The model predicts the presence of a tumor. |
| **No Tumor Found** | The model predicts a normal kidney image. |

---

## 9. Project Results

The project documentation includes example outputs for both normal and tumor kidney images, along with screenshots of the web application.

The reported model performance varies across sections of the original project documentation. Therefore, verified test-set performance metrics will be added after reviewing the actual training code and evaluation results.

### 9.1 Performance Evaluation Metrics

| Metric | Description |
|:---|:---|
| **Accuracy** | Measures the overall correctness of predictions. |
| **Precision** | Measures the proportion of positive predictions that are correct. |
| **Recall** | Measures the proportion of actual positive cases identified. |
| **Loss** | Measures the model's prediction error during training and evaluation. |

### 9.2 Model Output

The application is designed to display the classification result after processing the uploaded kidney CT scan image.

> **Note:** Actual model performance values and prediction screenshots should be added after verifying the trained model's evaluation results.

---

## 10. Installation and Setup

Follow the steps below to download and run the project on your local system.

### 10.1 Prerequisites

Make sure the following software and tools are installed:

- Python 3.x
- pip (Python Package Manager)
- Git
- Visual Studio Code

### 10.2 Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/ashwinrajendran2003/Kidney-Tumor-Detection.git
```

### 10.3 Navigate to the Project Directory

```bash
cd Kidney-Tumor-Detection
```

### 10.4 Install Required Dependencies

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

### 10.5 Run the Flask Application

Execute the following command:

```bash
python app.py
```

**Note:** The application entry-point filename and dependency file should match the actual project files.

---

## 11. Future Enhancements

The following improvements can be explored in future versions of this project:

- Experiment with advanced CNN architectures and transfer learning.
- Improve model generalization through additional validation.
- Incorporate Explainable AI techniques such as Grad-CAM.
- Explore kidney tumor localization and image segmentation.
- Improve the web application interface and prediction reporting.
- Evaluate model performance on independent medical imaging datasets.
- Improve prediction reliability through additional training and testing.

---

## 12. Disclaimer

This project is developed for **academic and educational purposes only**.

The predictions generated by the model are experimental and must not be considered medical diagnoses.

The system is intended for educational demonstration and research purposes. Clinical decisions should always be made by qualified healthcare professionals.

---

## 13. Project Contributors

The project was developed with contributions from:

1. **Shiva Phanindra**
2. **Ayyappa Reddy**

---

## 14. Acknowledgements

We acknowledge the guidance and support provided by our project guide and department during the development of this academic project.

We also acknowledge the resources and technologies that supported the development of this Deep Learning and Computer Vision application.

---

## 15. Project Information

| Category | Details |
|:---|:---|
| **Project Title** | Kidney Tumor Detection Using Deep Learning |
| **Domain** | Deep Learning |
| **Subdomain** | Computer Vision |
| **Application** | Medical Image Classification |
| **Model** | Convolutional Neural Network (CNN) |
| **Backend** | Python / Flask |
| **Deep Learning Framework** | TensorFlow / Keras |
| **Repository** | Kidney-Tumor-Detection |

---

<p align="center">

### Thank You for Visiting Our Project!

**Developed for Academic and Educational Purposes.**

</p>
