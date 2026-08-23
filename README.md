# 🎬 Netflix Rating Prediction using Machine Learning

A machine learning project that predicts the **content rating of Netflix titles** using metadata such as title, director, cast, country, categories, description, release year, and duration.

## 📌 Project Overview

This project uses the Netflix Titles dataset to build a classification model for predicting the rating of a Netflix movie or TV show.

The project demonstrates a complete machine learning workflow:

- Data loading
- Data cleaning
- Exploratory Data Analysis (EDA)
- Missing value handling
- Feature engineering
- Text preprocessing
- TF-IDF vectorization
- Categorical encoding
- Model training
- Model evaluation
- Rating prediction

## 🎯 Objective

The main objective is to build a machine learning model that can predict the **Netflix rating** of a title based on its available information.

### Target Variable

```text
rating
Input Features
title
type
director
cast
country
release_year
duration
listed_in
description
📂 Dataset

The project uses the Netflix Titles Dataset.

Dataset Columns
Column	Description
show_id	Unique identifier for each title
type	Movie or TV Show
title	Name of the title
director	Director of the title
cast	Cast members
country	Country of production
date_added	Date added to Netflix
release_year	Original release year
rating	Content rating
duration	Movie duration or number of seasons
listed_in	Categories/genres
description	Description of the title
🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook
🤖 Machine Learning Model

The project uses:

Logistic Regression

Logistic Regression is used as the classification algorithm to predict the Netflix content rating.

Text Processing

The following text fields are combined:

title
director
cast
country
listed_in
description

The combined text is converted into numerical features using:

TF-IDF (Term Frequency–Inverse Document Frequency)
Categorical Processing

The type column is converted using:

One-Hot Encoding
Numerical Features

The following numerical features are used:

release_year
duration_num
🔄 Machine Learning Workflow
Netflix Dataset
       ↓
Data Loading
       ↓
Data Cleaning
       ↓
Missing Value Handling
       ↓
Duplicate Removal
       ↓
Exploratory Data Analysis
       ↓
Feature Engineering
       ↓
TF-IDF Text Vectorization
       ↓
One-Hot Encoding
       ↓
Train/Test Split
       ↓
Logistic Regression
       ↓
Model Evaluation
       ↓
Rating Prediction
📊 Exploratory Data Analysis

The notebook analyzes:

Movie vs TV Show distribution
Netflix rating distribution
Release year distribution
Top Netflix categories
Missing values
Dataset structure
🧹 Data Preprocessing

The following preprocessing steps are performed:

Remove duplicate records
Handle missing values
Remove records with missing target values
Extract numeric values from duration
Combine multiple text columns
Remove extremely rare target classes
Split data into training and testing sets
📈 Model Evaluation

The model is evaluated using:

Accuracy
Precision
Recall
F1-score
Confusion Matrix

Example:

accuracy_score(y_test, y_pred)

Classification report:

classification_report(y_test, y_pred)
🔮 Prediction

The project includes a prediction function that allows users to enter information about a new Netflix title.

Example:

prediction = predict_rating(
    title="My New Adventure",
    type_="Movie",
    director="Unknown",
    cast="Actor A Actor B",
    country="United States",
    listed_in="Dramas, Comedies",
    description="A group of friends go on an exciting adventure.",
    release_year=2024,
    duration="110 min"
)

print("Predicted Netflix Rating:", prediction)
📁 Project Structure
Netflix-Rating-Prediction/
│
├── netflix_titles.csv
├── netflix_rating_prediction_ml.ipynb
├── README.md
└── requirements.txt
⚙️ Installation

Clone the repository:

git clone https://github.com/yourusername/Netflix-Rating-Prediction.git

Navigate to the project:

cd Netflix-Rating-Prediction

Install the required libraries:

pip install pandas numpy matplotlib seaborn scikit-learn jupyter
▶️ Run the Project

Start Jupyter Notebook:

jupyter notebook

Open:

netflix_rating_prediction_ml.ipynb

Run all cells sequentially.

📦 Requirements
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
🚀 Future Improvements

The project can be improved by:

Comparing multiple machine learning algorithms
Hyperparameter tuning
Using Random Forest
Using XGBoost
Using LightGBM
Using CatBoost
Implementing advanced NLP techniques
Building a Streamlit web application
Deploying the model online
Creating a Netflix recommendation system
💡 Key Learning Outcomes

Through this project, you will learn:

Data preprocessing
Exploratory data analysis
Feature engineering
Natural Language Processing
TF-IDF
Categorical encoding
Classification
Model evaluation
Machine learning pipelines
Making predictions with trained models
👨‍💻 Author

Abinesh M

B.Tech – Artificial Intelligence & Data Science

GitHub: technicalabinesh

⭐ Support

If you found this project useful, consider giving the repository a ⭐ on GitHub.
