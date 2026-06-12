# 🚗 Tesla Used Car Price Prediction Using Multiple Linear Regression

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Tesla%20Price%20Prediction&fontSize=45&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Machine%20Learning%20Regression%20Project&descAlignY=58&descSize=18" />

<br>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=24&pause=1000&color=00D4FF&center=true&vCenter=true&width=850&lines=Predicting+Tesla+Used+Car+Prices;Multiple+Linear+Regression+%7C+Decision+Tree+%7C+Random+Forest;Python+%7C+Pandas+%7C+Scikit-Learn+%7C+Machine+Learning" />

<br><br>

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge\&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple?style=for-the-badge\&logo=pandas)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge\&logo=scikitlearn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-red?style=for-the-badge\&logo=jupyter)
![Regression](https://img.shields.io/badge/Model-Regression-success?style=for-the-badge)

</div>

---

## 📌 Project Overview

This project predicts the **price of used Tesla cars** using machine learning regression techniques.
The model uses important car features such as:

* Manufacturing year
* Kilometers driven
* Car color

The main objective of this project is to understand how multiple input features affect car price and to build a regression model that can estimate Tesla car prices based on available vehicle details.

Although the project is focused on **Multiple Linear Regression**, additional regression models such as **Decision Tree Regressor**, **Random Forest Regressor**, and **Gradient Boosting Regressor** were also tested for performance comparison.

---

## 🎯 Problem Statement

Used car pricing depends on several factors, including vehicle age, mileage, and physical attributes such as color.
Manual price estimation can be inconsistent, so this project uses machine learning to create a data-driven price prediction system.

The goal is to build a regression model that predicts:

```text
Tesla Car Price = f(year, kilometers driven, color)
```

---

## 📂 Dataset Information

The dataset contains **255 records** and **4 columns**.

| Column  | Description                         |
| ------- | ----------------------------------- |
| `year`  | Manufacturing year of the Tesla car |
| `km`    | Kilometers driven                   |
| `color` | Color of the car                    |
| `price` | Actual selling price of the car     |

### Sample Data

| year |    km | color |   price |
| ---- | ----: | ----- | ------: |
| 2025 | 69000 | White | 2095000 |
| 2024 | 28500 | Black | 2280000 |
| 2024 | 50000 | White | 2090000 |
| 2024 | 42000 | White | 2180000 |
| 2024 | 15000 | White | 2300000 |

---

## 🧠 Machine Learning Workflow

```mermaid
graph TD
A[Load Dataset] --> B[Explore Data]
B --> C[Check Data Types]
C --> D[Select Features and Target]
D --> E[Encode Categorical Feature: Color]
E --> F[Train-Test Split]
F --> G[Train Regression Models]
G --> H[Generate Predictions]
H --> I[Evaluate Model Performance]
I --> J[Compare Model Results]
```

---

## 🛠️ Technologies Used

| Tool / Library                  | Purpose                                |
| ------------------------------- | -------------------------------------- |
| Python                          | Programming language                   |
| Pandas                          | Data loading and preprocessing         |
| NumPy                           | Numerical computation                  |
| Scikit-learn                    | Machine learning models and evaluation |
| Jupyter Notebook / Google Colab | Development environment                |

---

## 🔍 Data Preprocessing

The dataset contains one categorical column: `color`.

Since machine learning models require numerical input, the `color` column was converted using **one-hot encoding**.

```python
x = pd.get_dummies(x, columns=['color'], drop_first=False)
```

After encoding, the model used numerical features such as:

```text
year
km
color_Black
color_Blue
color_Burgundy
color_Gray
color_Navy Blue
color_Red
color_Silver Gray
color_Smoke Gray
color_White
```

---

## 🤖 Models Implemented

The following models were trained and compared:

| Model                       | Purpose                                  |
| --------------------------- | ---------------------------------------- |
| Multiple Linear Regression  | Main interpretable baseline model        |
| Decision Tree Regressor     | Captures non-linear decision rules       |
| Random Forest Regressor     | Ensemble model for better generalization |
| Gradient Boosting Regressor | Boosting-based regression model          |

---

## 📊 Model Performance

The notebook evaluated models using:

* MAE: Mean Absolute Error
* RMSE: Root Mean Squared Error
* R² Score for Linear Regression

### Performance Summary

| Model             |       MAE |       RMSE |
| ----------------- | --------: | ---------: |
| Linear Regression | 78,306.49 | 121,388.51 |
| Decision Tree     | 32,485.40 |  84,140.76 |
| Random Forest     | 49,593.74 |  84,376.70 |
| Gradient Boosting | 56,274.04 |  90,738.58 |

### Linear Regression R² Score

```text
R² Score: 0.3576
```

---

## 📈 Key Observations

* The dataset contains both numerical and categorical features.
* The `color` feature was successfully converted using one-hot encoding.
* Linear Regression provides a simple and interpretable baseline.
* Decision Tree achieved the lowest MAE and RMSE in the current notebook results.
* Mileage has a negative coefficient in Linear Regression, meaning higher kilometers driven generally reduce the predicted car price.
* Tree-based models performed better than Linear Regression, suggesting possible non-linear relationships in the data.

---

## 🧮 Evaluation Metrics Explained

### Mean Absolute Error

MAE shows the average absolute difference between actual and predicted prices.

```text
Lower MAE = Better model performance
```

### Root Mean Squared Error

RMSE penalizes larger prediction errors more strongly.

```text
Lower RMSE = More accurate predictions
```

### R² Score

R² explains how much variation in the target variable is explained by the model.

```text
Higher R² = Better explanation of price variation
```

---

## 🚀 How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/tesla-price-prediction-mlr.git
```

### 2. Navigate to the Project Folder

```bash
cd tesla-price-prediction-mlr
```

### 3. Install Required Libraries

```bash
pip install pandas numpy scikit-learn jupyter
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open the notebook file and run all cells step by step.

---

## 📁 Project Structure

```text
Tesla-Price-Prediction-MLR/
│
├── Teslay_Prediction_MLR.ipynb
├── teslay.csv
├── README.md
└── requirements.txt
```

---

## 📦 Requirements

Create a `requirements.txt` file with:

```text
pandas
numpy
scikit-learn
jupyter
```

---

## 💡 Future Improvements

This project can be improved further by:

* Evaluating models only on the test dataset instead of the full dataset
* Adding visualizations for actual vs predicted prices
* Adding feature importance charts for tree-based models
* Performing hyperparameter tuning
* Using cross-validation
* Adding more features such as car model, battery condition, location, ownership history, accident history, and service records
* Deploying the model using Streamlit or Flask

---

## 🧾 Important Note

The current notebook compares multiple regression models.
For a cleaner machine learning workflow, future versions should use:

```python
y_pred = model.predict(x_test)
```

instead of predicting on the full feature dataset.

This will give a more realistic view of model performance on unseen data.

---

## 🏆 Project Highlights

* Built a regression-based Tesla price prediction model
* Applied categorical encoding using pandas
* Compared multiple machine learning regression algorithms
* Evaluated models using MAE and RMSE
* Created an interpretable baseline using Multiple Linear Regression

---

## 👩‍💻 Author

**Rucha Deshmukh**

Master’s in Analytics
Data Analyst | Business Analyst | Machine Learning Enthusiast

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=130&section=footer" />

### ⭐ If you found this project helpful, please give it a star!

</div>
