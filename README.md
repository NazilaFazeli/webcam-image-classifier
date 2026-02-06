# Webcam Image Classifier

A beginner-friendly Convolutional Neural Network (CNN) trained on the **CIFAR-100** dataset.
This project focuses on understanding the fundamentals of image classification with deep learning and applying them in a simple, hands-on way.

The project is designed to run locally using **Jupyter Notebooks** and includes a small standalone webcam-based application for capturing and classifying images.

---

## Project Overview

This repository contains two main notebooks, each serving a distinct purpose:

### 1. `starter_notebook.ipynb`

* Load and preprocess the CIFAR-100 dataset
* Build and train a Convolutional Neural Network (CNN)
* Evaluate model performance (accuracy and loss)
* Visualize training history and sample predictions
* Save trained model weights for later use

### 2. `webcam_prediction.ipynb`

* Capture images using a webcam
* Display a visual bounding box to guide image capture
* Crop and store captured images locally
* Load the trained CNN model and saved weights
* Preprocess and classify captured images

This notebook acts as a simple **standalone application** that combines image capturing and prediction.

---

## Objectives

* Understand the structure and components of a CNN
* Learn how to preprocess image data for deep learning
* Train and evaluate a CNN on the CIFAR-100 dataset
* Make predictions and visualize results
* Explore basic model performance metrics
* Build a standalone webcam-based image classification application

---

## Repository Structure

```
.
├── starter_notebook.ipynb        # Model training and evaluation
├── webcam_prediction.ipynb       # Webcam capture and prediction
├── image/                        # Captured images
├── cnn_cifar100.weights.h5       # Saved model weights
├── requirements.txt
└── README.md
```

---

## Setup

### Environment

Please make sure you have **forked the repository** and set up a new virtual environment before running the notebooks.

> **Note:** Do not clone a git repository inside another git repository.

---

### macOS

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

---

### Windows

#### PowerShell

```powershell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

#### Git Bash

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## How to Run

1. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

2. Run `starter_notebook.ipynb` to train the model and save the weights.

3. Open `webcam_prediction.ipynb` to capture images and make predictions using the webcam.

---

## Notes and Limitations

* The model is trained on CIFAR-100, which contains very small images (32×32 pixels).
* Webcam images differ significantly from the training data, so predictions may be inaccurate.
* The project prioritizes learning, experimentation, and understanding over high accuracy.
* All code is intended for educational purposes.

---

Enjoy experimenting with CNNs and webcam-based image classification 🙂
# Webcam Image Classifier

A beginner-friendly Convolutional Neural Network (CNN) trained on the **CIFAR-100** dataset.
This project focuses on understanding the fundamentals of image classification with deep learning and applying them in a simple, hands-on way.

The project is designed to run locally using **Jupyter Notebooks** and includes a small standalone webcam-based application for capturing and classifying images.

---

## Project Overview

This repository contains two main notebooks, each serving a distinct purpose:

### 1. `starter_notebook.ipynb`

* Load and preprocess the CIFAR-100 dataset
* Build and train a Convolutional Neural Network (CNN)
* Evaluate model performance (accuracy and loss)
* Visualize training history and sample predictions
* Save trained model weights for later use

### 2. `webcam_prediction.ipynb`

* Capture images using a webcam
* Display a visual bounding box to guide image capture
* Crop and store captured images locally
* Load the trained CNN model and saved weights
* Preprocess and classify captured images

This notebook acts as a simple **standalone application** that combines image capturing and prediction.

---

## Objectives

* Understand the structure and components of a CNN
* Learn how to preprocess image data for deep learning
* Train and evaluate a CNN on the CIFAR-100 dataset
* Make predictions and visualize results
* Explore basic model performance metrics
* Build a standalone webcam-based image classification application

---

## Repository Structure

```
.
├── starter_notebook.ipynb        # Model training and evaluation
├── webcam_prediction.ipynb       # Webcam capture and prediction
├── image/                        # Captured images
├── cnn_cifar100.weights.h5       # Saved model weights
├── requirements.txt
└── README.md
```

---

## Setup

### Environment

Please make sure you have **forked the repository** and set up a new virtual environment before running the notebooks.

> **Note:** Do not clone a git repository inside another git repository.

---

### macOS

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

---

### Windows

#### PowerShell

```powershell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

#### Git Bash

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## How to Run

1. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

2. Run `starter_notebook.ipynb` to train the model and save the weights.

3. Open `webcam_prediction.ipynb` to capture images and make predictions using the webcam.

---

## Notes and Limitations

* The model is trained on CIFAR-100, which contains very small images (32×32 pixels).
* Webcam images differ significantly from the training data, so predictions may be inaccurate.
* The project prioritizes learning, experimentation, and understanding over high accuracy.
* All code is intended for educational purposes.

---

Enjoy experimenting with CNNs and webcam-based image classification 🙂