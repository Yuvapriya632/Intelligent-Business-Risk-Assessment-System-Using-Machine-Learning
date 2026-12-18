# Intelligent Business Risk Assessment System Using Machine Learning

An intelligent business risk assessment application developed using Machine Learning and Django. This project uses an XGBoost model to analyze business-related data and support business risk assessment through a web-based application.

## 🎥 Project Demo

[![Business Risk Assessment Project Demo](https://img.youtube.com/vi/t97F8GSzMeQ/0.jpg)](https://youtu.be/t97F8GSzMeQ?si=Lgr4-Wfw2hfgmOnu)

▶️ **[Watch Project Demo Video](https://youtu.be/t97F8GSzMeQ?si=Lgr4-Wfw2hfgmOnu)**

## 📊 Dataset

The dataset used in this project is available on Kaggle.

🔗 **[Business Risk Dataset – Kaggle](https://www.kaggle.com/datasets/yuvashrisankar/business-risk)**

## 🚀 Project Overview

The Intelligent Business Risk Assessment System aims to apply machine learning techniques to business-related data to support risk analysis and prediction.

The project integrates a trained XGBoost model with a Django web application, providing a user interface for interacting with the machine learning system.

## ✨ Key Features

- Machine Learning-based business risk assessment.
- XGBoost model integration.
- Data preprocessing and analysis.
- Django-based web application.
- User registration and login.
- Interactive prediction results.
- Data visualization interface.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | XGBoost |
| Data Processing | Pandas, NumPy |
| ML Libraries | Scikit-learn |
| Backend Framework | Django |
| Frontend | HTML, CSS |
| Database | SQLite |
| Development Tools | Jupyter Notebook, VS Code |
| Model Storage | Pickle |

## 📁 Project Structure

```text
Business_risk-ML/
│
└── Business_risk/
    │
    ├── backend/
    │   ├── data.csv
    │   ├── final.ipynb
    │   └── Xgb.pkl
    │
    └── frontend/
        ├── base/
        ├── Business/
        ├── static/
        │   ├── css/
        │   └── images/
        │
        ├── templates/
        │   ├── base.html
        │   ├── home.html
        │   ├── index.html
        │   ├── login.html
        │   ├── logout.html
        │   ├── result.html
        │   ├── signup.html
        │   └── visualization.html
        │
        ├── db.sqlite3
        ├── manage.py
        └── Xgb.pkl
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Yuvapriya632/Intelligent-Business-Risk-Assessment-System-Using-Machine-Learning.git
```

### 2. Navigate to the Project Folder

```bash
cd Intelligent-Business-Risk-Assessment-System-Using-Machine-Learning
```

### 3. Navigate to the Django Application

```bash
cd Business_risk/frontend
```

### 4. Install Dependencies

```bash
py -m pip install django pandas numpy scikit-learn xgboost
```

### 5. Run the Django Development Server

```bash
py manage.py runserver
```

### 6. Open the Application

Visit the following URL in your browser:

```text
http://127.0.0.1:8000/
```

## 🧠 Machine Learning Model

**Algorithm:** XGBoost (Extreme Gradient Boosting)

The project includes a trained model saved as a Pickle file (`Xgb.pkl`) for integration with the Django application.

The Jupyter Notebook (`final.ipynb`) contains the machine learning development workflow.

## 🎯 Project Objectives

- Apply machine learning techniques to business risk assessment.
- Explore business-related datasets.
- Integrate a trained ML model into a web application.
- Build an interactive system using Django.
- Gain practical experience in end-to-end machine learning application development.

## 👩‍💻 Developer

**Yuvapriya S**

AI & Machine Learning Engineer

- GitHub: [Yuvapriya632](https://github.com/Yuvapriya632)
- Kaggle: [yuvashrisankar](https://www.kaggle.com/yuvashrisankar)

---
