# Clinical Decision-Support Agent for Heart-Disease Risk

## Project Description

This project is an educational AI-based decision-support system designed to estimate heart-disease risk using patient health information.

The system combines machine learning algorithms, forward chaining, and search algorithms to demonstrate how artificial intelligence techniques can support decision-making.

This project is for academic and educational purposes only. It is not a medical diagnostic tool.

## Objectives

- Develop machine learning models for heart-disease risk prediction.
- Implement forward chaining for rule-based reasoning.
- Implement Uniform-Cost Search and A* Search.
- Evaluate model performance using accuracy, precision, recall, and F1-score.
- Develop a Streamlit application for user interaction.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Joblib

## Machine Learning Algorithms

1. Logistic Regression
2. Gaussian Naive Bayes
3. Perceptron
4. Multi-Layer Perceptron (MLP)

## Project Structure

heart_disease_agent/
|
|-- data/
|-- models/
|-- reports/
|-- src/
|-- app.py
|-- train.py
|-- requirements.txt
|-- README.md

## Installation

1. Clone the repository.
2. Open the project folder in a terminal.
3. Create and activate a virtual environment.
4. Install the required packages:

   pip install -r requirements.txt

## Training the Models

Run:

   python train.py

This trains and evaluates the machine learning models and saves the trained model and scaler.

## Running the Application

Run:

   streamlit run app.py

Open the local URL displayed in the terminal to use the application.

## Disclaimer

The system is an academic prototype. Its predictions and rule-based results are not clinically validated and should not be used for medical decisions.
# heart-disease-risk-assessment-agent
