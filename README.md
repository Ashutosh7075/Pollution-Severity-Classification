Pollution Severity Classification
Project Overview

This project analyzes global environmental pollution data and applies machine learning techniques to classify countries into different pollution severity levels: Low, Medium, and High.

The classification is based on several environmental and economic indicators such as air pollution, water pollution, industrial waste production, energy consumption, and CO₂ emissions.

The goal of this project is to demonstrate how machine learning models can help analyze environmental data and support data-driven environmental policy decisions.

Dataset

The dataset contains environmental and economic indicators for multiple countries.

Dataset Features

Country

Year

Air Pollution Index

Water Pollution Index

Soil Pollution Index

Industrial Waste (in tons)

Energy Recovered (in GWh)

CO2 Emissions (in MT)

Renewable Energy (%)

Plastic Waste Produced (in tons)

Energy Consumption Per Capita (in MWh)

Population (in millions)

GDP Per Capita (in USD)

The dataset contains 200 records and 13 features.

Project Workflow

The project follows a typical machine learning pipeline:

1. Data Loading

The dataset is loaded using Pandas for analysis and processing.

2. Data Preprocessing

Checking missing values

Encoding categorical variables

Feature scaling using StandardScaler

3. Feature Engineering

A target variable called Pollution_Level is created to classify countries into pollution severity levels.

4. Model Training

Three machine learning algorithms were implemented:

Naive Bayes

K-Nearest Neighbors (KNN)

Decision Tree

5. Model Evaluation

Models were evaluated using:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

Machine Learning Models Used
Naive Bayes

Naive Bayes is a probabilistic classifier based on Bayes' Theorem. It assumes independence between features and provides a fast baseline model for classification tasks.

K-Nearest Neighbors (KNN)

KNN is a distance-based algorithm that classifies data points based on the majority class among their nearest neighbors.

Decision Tree

Decision Tree models split data into branches based on feature conditions and provide interpretable classification results.

Results

The models were compared based on their classification performance.

Naive Bayes provided a quick baseline model.

KNN performed well with optimized neighbors.

Decision Tree captured complex relationships between environmental features.

Overall, KNN and Decision Tree showed strong performance in predicting pollution severity levels.

Technologies Used

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

Jupyter Notebook

Repository Structure
Pollution-Severity-Classification
│
├── Global_Pollution_Analysis.ipynb
├── Global_Pollution_Analysis.csv
└── README.md
Key Insights

Industrial waste production is strongly linked with higher pollution levels.

Countries with higher CO₂ emissions tend to have more severe pollution.

Renewable energy adoption can significantly reduce pollution impact.

Future Improvements

Future work could include:

Using larger global datasets

Applying advanced models such as Random Forest or Gradient Boosting

Building a real-time pollution monitoring dashboard

Author

Ashutosh
B.Tech – Computer Science and Business Systems
