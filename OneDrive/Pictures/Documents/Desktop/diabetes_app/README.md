# AI-Based Early Prediction System for Gestational Diabetes Mellitus (GDM)

## Overview
This project is a comprehensive web application designed to predict the risk of Gestational Diabetes Mellitus (GDM) in pregnant women using advanced Machine Learning algorithms. The system provides an intuitive interface for patients and doctors to assess risk, visualize contributing factors, and receive automated medical advice via email.

It is built using a **React.js** frontend and a **Python Flask** backend, integrating a trained ML model to provide real-time predictions with **97.02% accuracy**.

---

## 🏗️ System Architecture

The system follows a client-server architecture:

1.  **Frontend (Client)**: Built with **React.js + Vite** and **Tailwind CSS**.
    *   Collects patient medical data via a responsive form.
    *   Visualizes model performance and feature importance using **Recharts**.
    *   Communicates with the backend via RESTful APIs.

2.  **Backend (Server)**: Built with **Python Flask**.
    *   **Data Processing**: Handles incoming JSON data and CSV file uploads.
    *   **ML Engine**: Loads a pre-trained **K-Nearest Neighbors (KNN)** model (best performer among 4 evaluated models).
    *   **Explainability Module**: Extracts feature importance (using Random Forest surrogate data) to explain *why* a prediction was made.
    *   **Notification Service**: Triggers mock emails with precautions and medication guidelines for high-risk cases.

3.  **Machine Learning Pipeline**:
    *   **Dataset**: `Gestational Diabetic Dat Set (1).csv` (15 Features).
    *   **Preprocessing**: Mean Imputation for missing values.
    *   **Model serialization**: Trained models are saved as `.pkl` files.

---

## 🧠 Machine Learning Algorithms

We trained and evaluated four different supervised learning algorithms to select the best model for this application.

### 1. Algorithms Used
*   **K-Nearest Neighbors (KNN)**: Selected as the **Best Model**.
*   **Random Forest Classifier**: Used for extraction of Feature Importance.
*   **Gradient Boosting Classifier**
*   **Logistic Regression**

### 2. Performance Metrics
The models were evaluated on Accuracy, Precision, Recall, and F1-Score.

| Model | Accuracy | Precision | Recall | F1 Score |
| :--- | :--- | :--- | :--- | :--- |
| **K-Nearest Neighbors** | **97.02%** | **97.06%** | **97.02%** | **97.03%** |
| Logistic Regression | 96.88% | 96.89% | 96.88% | 96.88% |
| Random Forest | 96.74% | 96.78% | 96.74% | 96.75% |
| Gradient Boosting | 96.74% | 96.75% | 96.74% | 96.74% |

---

## 🚀 Key Features

### 1. Predictive Risk Assessment
*   **Manual Prediction**: Users enter 15 clinical parameters (Age, BMI, Glucose, BP, etc.) to get an instant risk level (*Low, Medium, or High*).
*   **Probability Score**: Returns the exact probability of GDM (e.g., 85.4%).

### 2. Batch Processing
*   **CSV Upload**: Healthcare providers can upload a CSV file containing data for hundreds of patients.
*   **Bulk Analysis**: The system processes the file and returns a downloadable report with predictions for every patient.

### 3. Explainable AI (XAI)
*   **Feature Importance Graph**: A visual bar chart displays which medical factors contributed most to the prediction (e.g., "High OGTT" or "BMI > 30").
*   **Personalized Insights**: Helps doctors understand the "why" behind the risk score.

### 4. Automated & Intelligent Notifications
*   **Email Alerts**: The system simulates sending emails to both the **Patient** and **Doctor**.
*   **Context-Aware Advice**:
    *   *High Risk*: Suggests insulin therapy consultation, strict diet, and frequent glucose monitoring.
    *   *Medium Risk*: Suggests dietary modifications and moderate exercise.
    *   *Low Risk*: Encourages maintaining a healthy lifestyle.

### 5. Performance Dashboard
*   A dedicated page comparing the performance of all 4 algorithms using interactive charts.

---

## 📋 Medical Features Used
The model is trained on 15 key health indicators:
1.  **Age**
2.  **No. of Pregnancies**
3.  **Gestation in Previous Pregnancy**
4.  **BMI** (Body Mass Index)
5.  **HDL** (High-Density Lipoprotein)
6.  **Family History**
7.  **Unexplained Prenatal Loss**
8.  **Large Child / Birth Defects**
9.  **PCOS** (Polycystic Ovary Syndrome)
10. **Systolic BP**
11. **Diastolic BP**
12. **OGTT** (Oral Glucose Tolerance Test)
13. **Hemoglobin**
14. **Sedentary Lifestyle**
15. **Prediabetes**

---

## 🛠️ Installation & Setup

### Prerequisites
*   Python 3.8+
*   Node.js 16+

### 1. Backend Setup
```bash
# Navigate to server
cd server

# Install dependencies
pip install -r requirements.txt

# Train the models (Generates gdm_model.pkl and metrics.json)
python train_model.py

# Start the Flask API
python app.py
```
*Server runs at: `http://localhost:5000`*

### 2. Frontend Setup
```bash
# Navigate to client
cd client

# Install dependencies
npm install

# Start the React App
npm run dev
```
*App runs at: `http://localhost:5173`*

---

## 🔌 API Endpoints

*   `POST /api/predict`: detailed prediction with risk level, advice, and top features.
*   `POST /api/upload`: Process batch CSV uploads.
*   `GET /api/metrics`: Retrieve model performance stats for the dashboard.
*   `GET /api/feature-importance`: Retrieve global feature importance scores.
*   `GET /api/health`: System health check.

---

## 🔮 Future Enhancements
*   Integration with real SMTP server for live emails.
*   User authentication for doctors and patients.
*   Historical data tracking and trend analysis for patients.
