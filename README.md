🧠 AI Powered Fraud Risk Prediction System
📘 Overview

This project implements an AI-driven Fraud Detection System that uses Self-Organizing Maps (SOM) for anomaly detection and a Neural Network (ANN) for supervised fraud risk prediction. It identifies suspicious credit card applications by analyzing customer data and visualizing potential fraud patterns.

🚀 Features

Unsupervised fraud detection using SOM

Supervised fraud prediction using Artificial Neural Network

Customer-level fraud risk scoring

Heatmap visualization of SOM grid for anomaly identification

Automatic extraction of high-risk customers

🧩 Workflow

Data Loading: Import credit card dataset (Credit_Card_Applications.csv).

Preprocessing: Normalize data using MinMaxScaler.

SOM Training:

Build a 10×10 grid Self-Organizing Map.

Visualize distance map to identify anomalies.

Fraud Extraction:

Identify potential fraud nodes from SOM (e.g., (5,9), (6,9)).

Extract corresponding records.

ANN Training:

Train neural network using features and fraud labels.

Predict fraud probability for all customers.

Results:

Rank customers by fraud probability.

Highlight the most likely fraudulent applications.

📊 Technologies Used
Category	Tools / Libraries
Data Handling	Pandas, NumPy
Visualization	Matplotlib
Unsupervised Learning	MiniSom
Supervised Learning	Keras / TensorFlow
Preprocessing	Scikit-learn
⚙️ Installation
git clone https://github.com/your-username/AI_Powered_Fraud_Risk_Prediction_System.git
cd AI_Powered_Fraud_Risk_Prediction_System
pip install -r requirements.txt


To run:

jupyter notebook AI_Powered_Fraud_Risk_Prediction_System.ipynb

📈 Example Output

SOM distance map showing high-risk nodes

List of suspicious customer IDs

Fraud probability table ranked in descending order

🧠 Future Improvements

Integrate Autoencoders or Isolation Forest for advanced anomaly detection

Build Streamlit dashboard for interactive fraud insights

Deploy the model with Flask or FastAPI

Real-time fraud scoring using live financial data

🧑‍💻 Author

Pranay Soni
Data Science & Machine Learning Enthusiast
