# 🔥 LPG Gas Cylinder Remaining Life Prediction

## 📌 Project Overview

The **LPG Gas Cylinder Remaining Life Prediction** project is a Machine Learning-based application designed to estimate the number of days an LPG gas cylinder will last based on household cooking habits and usage patterns.

The model uses **Linear Regression** to predict the remaining days of an LPG cylinder using factors such as family members, meals per day, daily cooking hours, number of burners used, and cylinder capacity.

## 🎯 Project Objectives

- Predict the estimated remaining life of an LPG gas cylinder.
- Analyze household LPG consumption patterns.
- Understand the impact of cooking habits on gas cylinder usage.
- Apply Machine Learning to solve a real-world household problem.

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Linear Regression
- Joblib
- Streamlit
- Jupyter Notebook

## 📊 Dataset Information

The project uses an LPG Cylinder Life Sample Dataset containing **500 records**.

### Input Features

| Feature | Description |
|---|---|
| Family Members | Number of family members |
| Meals Per Day | Daily meals prepared |
| Daily Cooking Hours | Average cooking hours per day |
| Burners Used | Number of burners used |
| Cylinder Capacity | LPG cylinder capacity in kg |

### Target Variable

- `remaining_days` – Estimated number of days the LPG cylinder will last.

## ⚙️ Project Workflow

1. Importing Required Libraries
2. Loading the Dataset
3. Data Exploration and Understanding
4. Checking Missing Values
5. Checking Duplicate Records
6. Feature Selection and Target Variable Selection
7. Train-Test Split (80:20)
8. Model Training using Linear Regression
9. Making Predictions
10. Model Evaluation
11. Saving the Trained Model using Joblib
12. Streamlit Application Integration

## 🤖 Machine Learning Algorithm

**Linear Regression**

Linear Regression is used to estimate the relationship between household cooking habits and the remaining life of an LPG cylinder.

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

## 📈 Model Evaluation

The model was evaluated using the following performance metrics:

| Evaluation Metric | Result |
|---|---:|
| R² Score | 0.1042 |
| Mean Absolute Error (MAE) | 15.4335 |
| Mean Squared Error (MSE) | 329.0799 |

**Note:** The current R² score indicates limited predictive performance. Further feature engineering, additional relevant data, and model experimentation are required to improve prediction accuracy.

## 💻 Installation & Setup

**Step 1: Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Navigate to the Project Directory**

```bash
cd LPG_GAS_LIFE
```

**Step 3: Install Required Libraries**

```bash
pip install pandas numpy scikit-learn joblib streamlit
```

**Step 4: Run the Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Run the Streamlit Application**

```bash
streamlit run Lpgapp.py
```

Make sure the dataset (`lpg_cylinder_life_sample_dataset.csv`), trained model (`linear_model.pkl`), and Streamlit application (`Lpgapp.py`) are available in the appropriate project directory.

## 📁 Project Structure

```text
LPG_GAS_LIFE/
│
├── LPG_GAS_LIFE.ipynb
├── lpg_cylinder_life_sample_dataset.csv
├── linear_model.pkl
├── Lpgapp.py
├── requirements.txt
└── README.md
```

## 🚀 Future Improvements

- Improve model accuracy through feature engineering.
- Experiment with Random Forest and Decision Tree Regression.
- Use larger and more realistic LPG consumption datasets.
- Develop an interactive Streamlit dashboard.
- Deploy the application on Streamlit Community Cloud.

## 👨‍💻 Author

**Er. Pavan Sain**

B.Tech – Computer Science & Engineering

Machine Learning | Data Science | Artificial Intelligence

---

⭐ If you find this project useful, don't forget to give it a star on GitHub!
