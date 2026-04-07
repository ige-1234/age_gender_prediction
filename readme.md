# Age and Gender Prediction from Chest X-Ray Images

**Project Overview**  
This is a Flask-based web application that predicts **age** and **gender** from chest X-ray images using deep learning models built with TensorFlow/Keras.

The application allows users to upload a chest X-ray image and receive instant predictions for the person's age and gender.

---

## Features

- Simple web interface for uploading chest X-ray images (`.png` format)
- Automatic image preprocessing (grayscale, negative, resize to 128×128)
- Two separate models:
  - **Age Prediction** – Regression model
  - **Gender Prediction** – Binary Classification (Male/Female)
- Results displayed immediately on the same page

---

## Project Structure
Project Code/
├── app/
│   ├── app.py                  # Main Flask application
│   ├── model.py                # Image preprocessing and prediction logic
│   ├── static/
│   │   ├── input.png           # Temporary uploaded image
│   │   └── output.jpg          # Optional output image
│   └── templates/
│       └── index.html          # Web frontend
├── ML_model/
│   ├── agegender.ipynb         # Training notebook
│   ├── model_age.h5            # Trained age regression model
│   └── model_gender.h5         # Trained gender classification model
└── uploads/                    # Sample test X-ray images
text---

## Technologies Used

- **Backend**: Flask (Python)
- **Deep Learning**: TensorFlow / Keras
- **Image Processing**: OpenCV, PIL, NumPy
- **Frontend**: HTML with Jinja2

---

## How It Works

1. User uploads a chest X-ray image (`.png`).
2. The image is automatically:
   - Converted to grayscale
   - Inverted (negative)
   - Resized to 128×128 pixels
   - Normalized
3. The processed image is passed to both models:
   - `model_age.h5` predicts the age
   - `model_gender.h5` predicts the gender (0 = Female, 1 = Male)
4. Predicted age and gender are shown on the webpage.

---

## Model Performance

**Gender Classification:**
- Accuracy: **96.11%**
- Precision: **93.68%**
- Recall: **97.31%**
- F1-Score: **95.46%**

**Age Regression:**
- R² Score: **0.8015**

---

## Setup & Installation

### 1. Extract the Project
Extract the provided zip file and navigate to the project folder.

### 2. Install Dependencies

```bash
pip install flask tensorflow opencv-python numpy pillow
3. Run the Application
Bashcd app
python app.py
Open your browser and visit:
http://127.0.0.1:5000

Usage

Upload a chest X-ray image in .png format.
Click submit.
The predicted age and gender will be displayed.

Note: Best results are obtained with chest X-rays similar to the training dataset.