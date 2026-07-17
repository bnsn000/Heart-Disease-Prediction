# Heart Disease Prediction Web App

Created by Bianca

## Overview

This project is a complete end-to-end machine learning solution for predicting whether a person is likely to have heart disease. It combines a Flask web application, a modular ML pipeline, data processing, model training, evaluation, and experiment tracking. The goal is to make predictions easy to use through a simple web interface while keeping the underlying workflow organized and reproducible.

## Project Goals

- Predict heart disease risk using medical and lifestyle features
- Provide a user-friendly web interface for real-time prediction
- Build a clean, modular machine learning pipeline
- Track experiments and model performance with MLflow
- Version data and pipeline steps with DVC

## Features

- Interactive web app built with Flask
- Input form for patient health information
- Prediction pipeline using trained machine learning models
- Modular project structure for data ingestion, transformation, training, and evaluation
- Experiment tracking with MLflow
- Data versioning with DVC
- Docker support for containerized deployment

## Tech Stack

- Python
- Flask
- Pandas
- NumPy
- Scikit-learn
- Seaborn
- Matplotlib
- MLflow
- DVC
- CatBoost
- XGBoost
- Docker

## Dataset

The project uses a heart disease dataset containing medical attributes such as:

- Age
- Sex
- Chest pain type
- Resting blood pressure
- Cholesterol
- Fasting blood sugar
- Resting ECG results
- Maximum heart rate achieved
- Exercise-induced angina
- Oldpeak
- Slope of ST segment
- Number of major vessels
- Thalassemia
- Target label

The dataset is used to train a classification model that predicts whether heart disease is present or not.

## Project Structure

```text
Heart-Disease-Prediction/
+-- app.py
+-- Dockerfile
+-- dvc.yaml
+-- requirements.txt
+-- setup.py
+-- test.py
+-- Artifacts/
+-- logs/
+-- mlruns/
+-- Notebook_Experiments/
+-- src/
�   +-- Heart/
�       +-- components/
�       �   +-- Data_ingestion.py
�       �   +-- Data_transformation.py
�       �   +-- Model_evaluation.py
�       �   +-- Model_trainer.py
�       +-- pipeline/
�       �   +-- Prediction_pipeline.py
�       �   +-- Training_pipeline.py
�       +-- utils/
�       �   +-- utils.py
�       +-- exception.py
+-- static/
+-- templates/
�   +-- index.html
�   +-- result.html
�   +-- error.html
```

## How the Project Works

1. The user enters health-related input values in the web form.
2. The Flask app collects the values and passes them to the prediction pipeline.
3. The pipeline transforms the input data into the format expected by the trained model.
4. The trained model predicts whether the patient is likely to have heart disease.
5. The result is displayed in the browser.

## Model Training and Evaluation

The project includes modular components for:

- Data ingestion
- Data transformation
- Model training
- Model evaluation

The training pipeline supports experiment tracking and performance evaluation using metrics such as:

- Accuracy
- Precision
- Recall
- F1 Score

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Heart-Disease-Prediction
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

On Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python app.py
```

Then open your browser and go to:

```text
http://127.0.0.1:5000
```

## Docker Usage

Build the Docker image:

```bash
docker build -t heart-disease-app .
```

Run the container:

```bash
docker run -p 5000:5000 heart-disease-app
```

## MLflow and DVC

This project uses MLflow to track experiment runs and performance metrics, and DVC to manage data and pipeline versions.

### MLflow

You can view experiment results in the mlruns folder or configure a remote tracking server if needed.

### DVC

The pipeline is defined in dvc.yaml and can be reused for reproducible machine learning workflows.

## Testing

A basic test file is included in the repository:

```bash
python test.py
```

## Contribution

Contributions are welcome. If you would like to improve the project, feel free to fork the repository, make your changes, and submit a pull request.

## License

This project is open-source and can be used for learning and development purposes.

## Contact

Created by Bianca
