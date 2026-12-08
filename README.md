# 🧠 Mental Health Signal – Student Wellness Analytics

A Machine Learning-based web application that predicts a student's mental health score using social media habits, academic activities, lifestyle patterns, and stress levels.

## 🌐 Live Demo

[**Try Mental Health Signal**](https://mental-health-system-1-m8l6.onrender.com)

## 📌 Project Overview

Mental Health Signal is a student wellness analytics project that uses Machine Learning to estimate a mental health score based on different lifestyle and digital behavior factors.

The project follows a complete Machine Learning workflow, including data collection, data cleaning, exploratory data analysis, feature engineering, preprocessing, model training, evaluation, and deployment through FastAPI.

**Note:** This application is an educational prediction tool, not a clinical assessment or medical diagnosis.

## 🎯 Objectives

- Analyze the relationship between social media usage and student mental health scores.
- Understand how sleep, study hours, physical activity, and stress relate to mental health scores.
- Build and evaluate regression models.
- Deploy a trained Machine Learning model using FastAPI.
- Provide an interactive web interface for predictions.

## 📊 Dataset Information

**Dataset:** Student Social Media and Mental Health Impact

- Total records: 5,000 students
- Total columns: 13
- Target variable: Mental_Health_Score
- Problem type: Supervised Machine Learning – Regression

### Important Features

| Feature | Description |
|---|---|
| Age | Student age |
| Gender | Gender |
| Country | Country |
| Academic_Level | Academic level |
| Avg_Daily_Usage_Hours | Average social media usage |
| Daily_Unlocks | Daily phone unlocks |
| Most_Used_Platform | Most-used social media platform |
| Purpose_Of_Use | Main purpose of platform usage |
| Study_Hours | Daily study hours |
| Sleep_Hours_Per_Night | Sleep duration |
| Physical_Activity_Hours | Physical activity duration |
| Stress_Level | Reported stress category |
| Mental_Health_Score | Prediction target |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Model development and EDA |
| FastAPI | Backend API |
| Pydantic | Input validation |
| HTML | Web structure |
| CSS | Web styling |
| JavaScript | Frontend interaction |
| Joblib | Model serialization |

## ⚙️ Project Workflow

1. Dataset collection and loading
2. Data exploration and understanding
3. Data cleaning and preprocessing
4. Exploratory Data Analysis (EDA)
5. Data visualization
6. Feature engineering
7. Categorical encoding
8. Train-test splitting
9. Feature scaling and preprocessing
10. Machine Learning model building
11. Model evaluation
12. Hyperparameter tuning
13. Model saving using Joblib
14. FastAPI backend development
15. Frontend integration
16. Web application deployment

## 🤖 Machine Learning Algorithms

### 1. Linear Regression
Used as a baseline regression model to predict the continuous mental health score.

### 2. Random Forest Regressor
Used to learn nonlinear relationships between student lifestyle factors and mental health scores.

### 3. Hyperparameter Tuning
RandomizedSearchCV with 5-fold cross-validation was used to search for better Random Forest hyperparameters.

### Evaluation Metrics

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## 🌟 Application Features

- Student information input form
- Social media usage information
- Academic and lifestyle information
- Stress level selection
- Machine Learning-based score prediction
- FastAPI prediction endpoint
- Interactive results interface

## 📁 Project Structure

```
Mental-Health-Score/
│
├── ML_Project.ipynb
├── ML Project.html
├── Mental_Health_Model.pkl
├── Student Social Media And Mental Health Impact.csv
│
├── main.py
├── requirements.txt
│
├── index.html
├── style.css
├── script.js
│
└── README.md
```

## 🚀 Run Locally

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Mental-Health-Score
```

### Step 2: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Start the FastAPI server

```bash
uvicorn main:app --reload
```

### Step 4: Open API documentation

Visit:

```
http://127.0.0.1:8000/docs
```

The interactive Swagger documentation allows you to test the prediction API.

### Step 5: Open the frontend

Open index.html using a local development server and ensure the frontend API URL points to your running FastAPI backend.

## 🔗 API Information

**Endpoint:** POST /predict

The API accepts student information and returns a predicted mental health score.

Example response:

```json
{
  "predicted_mental_health_score": 6.78
}
```

The actual result depends on the input values and the loaded model.

## 📈 Learning Outcomes

Through this project, I gained practical experience in:

- Data preprocessing and feature engineering
- Exploratory Data Analysis
- Regression algorithms
- Model evaluation and hyperparameter tuning
- Building Machine Learning pipelines
- Developing REST APIs using FastAPI
- Integrating frontend and backend
- Deploying Machine Learning applications

## 🔮 Future Improvements

- Add more student wellness indicators.
- Improve model performance through further experimentation.
- Add historical prediction tracking.
- Develop a student wellness dashboard.
- Improve data privacy and security.

## ⚠️ Disclaimer

This project is developed for educational and learning purposes. The predicted score is not a medical diagnosis, psychological assessment, or substitute for professional mental health support.

⭐ If you find this project interesting, consider giving this repository a star!
