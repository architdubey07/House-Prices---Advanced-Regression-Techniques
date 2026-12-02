# House Price Prediction 🏡

An end-to-end Machine Learning project to predict residential house prices using the **Ames Housing Dataset** from the Kaggle *House Prices: Advanced Regression Techniques* competition.

This project explores the complete regression workflow, from understanding and preprocessing raw data to training a model, evaluating its performance, and submitting predictions to Kaggle.

## 📌 Project Overview

The goal is to predict the final sale price of houses based on various features such as:

- Overall quality and condition
- Living area and basement area
- Garage capacity
- Year built
- Neighborhood
- Number of rooms and bathrooms

The project uses **Ridge Regression** as the initial model and applies a preprocessing pipeline to handle numerical and categorical features.

## 📊 Dataset

Dataset: [House Prices – Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

The dataset contains information about residential properties in Ames, Iowa.

| Dataset | Rows | Columns |
|---|---:|---:|
| Training data | 1,460 | 81 |
| Test data | 1,459 | 80 |

The target variable is `SalePrice`.

The training dataset contains the target price, while the test dataset is used to generate predictions for the Kaggle submission.

## 🧠 Project Workflow

### 1. Exploratory Data Analysis (EDA)

- Examined dataset structure and statistical summaries
- Analyzed the distribution of house prices
- Identified skewness and potential outliers
- Visualized relationships between features and house prices
- Used correlation analysis to identify important numerical features

### 2. Data Preprocessing

- Separated features and target variable
- Removed the `Id` column from model features
- Identified numerical and categorical columns
- Imputed missing numerical values using the median
- Filled missing categorical values with `"Missing"`
- Applied One-Hot Encoding to categorical features
- Standardized numerical features

### 3. Model Training

The initial model uses **Ridge Regression**, a regularized linear regression algorithm.

Ridge Regression helps control large model coefficients by adding an L2 regularization penalty.

House prices were log-transformed using `log1p()` during training to better handle the skewed target distribution.

### 4. Model Evaluation

The model was evaluated using:

- Train-validation split
- 5-fold cross-validation
- Root Mean Squared Logarithmic Error (RMSLE)

RMSLE is the evaluation metric used by the Kaggle competition. A lower score indicates better performance.

## 🏆 Results

| Evaluation | RMSLE |
|---|---:|
| Validation score | 0.13647 |
| 5-fold cross-validation mean | 0.13957 |
| Kaggle submission score | **0.13267** |

The Kaggle submission was successfully accepted.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 3. Download the dataset

Download the competition dataset from Kaggle and place the following files in the project directory:

```text
train.csv
test.csv
sample_submission.csv
```

### 4. Run the notebook

Open the Jupyter Notebook and execute the cells sequentially to explore the data, preprocess features, train the model, evaluate performance, and generate predictions.

## 📁 Project Structure

```text
House-Price-Prediction/
│
├── notebook.ipynb
├── README.md
├── train.csv
├── test.csv
├── sample_submission.csv
└── submission.csv
```

*Dataset and submission files may be excluded from the repository depending on file size and Kaggle dataset terms.*

## 🔮 Future Improvements

- Compare Ridge Regression with Random Forest and Gradient Boosting
- Perform hyperparameter tuning
- Explore additional feature engineering
- Improve handling of outliers and missing values
- Experiment with advanced models such as XGBoost and LightGBM

## 📚 What I Learned

Through this project, I practiced:

- Exploratory data analysis
- Feature selection and preprocessing
- Handling missing data
- Encoding categorical variables
- Building Scikit-learn pipelines
- Preventing data leakage
- Cross-validation
- Regression model evaluation
- Preparing Kaggle submissions

## 👨‍💻 Author

**Archit Dubey**

B.Tech Mathematics & Computing

[GitHub](https://github.com/Archit-tech07)

---

*This project was developed as part of my journey to strengthen my Machine Learning fundamentals through hands-on implementation.*