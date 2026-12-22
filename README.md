# Bank Marketing Classification – MLOps Project

## Project Overview

This project aims to build a Machine Learning classification system using the Bank Marketing dataset.

The main objective is to predict whether a customer will subscribe to a bank term deposit after being contacted during a marketing campaign.

The project covers data preprocessing, exploratory data analysis, model training, performance evaluation, hyperparameter optimization, and model serialization.

## Dataset

**Dataset:** Bank Marketing Dataset  
**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/222/bank+marketing)

The dataset contains customer information and details about bank marketing campaigns.

### Target Variable

The target column is `y`:

- `yes`: The customer subscribed to a term deposit.
- `no`: The customer did not subscribe.

For Machine Learning, the target is encoded as:

- `yes` → 1
- `no` → 0

## Project Workflow

### 1. Data Collection
- Download the Bank Marketing dataset.
- Extract the ZIP archive.
- Load the CSV file using Pandas.

### 2. Data Exploration
- Inspect the dataset structure.
- Analyze data types and descriptive statistics.
- Identify missing and unknown values.
- Examine the target variable distribution.

### 3. Data Cleaning
- Replace `unknown` values with NaN.
- Handle missing categorical values using the mode.

### 4. Feature Engineering
- Apply One-Hot Encoding using `pd.get_dummies()`.
- Convert the target variable into binary values.

### 5. Data Splitting and Scaling
- Separate features and target.
- Split the dataset into training and testing sets.
- Apply StandardScaler to numerical features.
- Fit the scaler on training data and transform the test data.

### 6. Model Training

Three classification algorithms are compared:

- Logistic Regression
- Random Forest Classifier
- Linear Support Vector Machine (SVM)

### 7. Model Evaluation

The models are evaluated using:

- Accuracy
- F1-score
- Confusion Matrix
- Classification Report

The initial Random Forest model achieved an F1-score of **0.5480**, according to the notebook results.

### 8. Handling Class Imbalance

The project uses `class_weight='balanced'` to give more importance to the minority class.

Confusion matrices are used to analyze the impact of this technique.

### 9. Hyperparameter Optimization

GridSearchCV is applied to optimize the Random Forest model.

Parameters explored:

- `n_estimators`: 50 and 100
- `max_depth`: 5, 10 and 20
- `class_weight`: balanced

The optimization uses 3-fold cross-validation and F1-score.

### 10. Model Serialization

The optimized model and fitted scaler are saved using Joblib:

- `best_bank_model.pkl`
- `scaler.pkl`

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine Learning |
| Joblib | Model serialization |
| Git | Version control |
| GitHub | Project hosting |

## Project Structure

```text
Bank-Marketing-MLOps/
│
├── README.md
├── notebooks/
│   └── ETAPE1_MLOps_Classification_Banking.ipynb
│
├── models/
├── images/
└── .gitignore
```

## How to Run the Project

### Using Google Colab

1. Open the notebook in Google Colab.
2. Run the cells in order.
3. Connect Google Drive when requested.
4. Execute the data preparation and model training steps.
5. Evaluate and save the trained model.

### Using Visual Studio Code

1. Clone or download this repository.
2. Install Python and the Jupyter extension in VS Code.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn joblib jupyter ipykernel
```

4. Open the notebook.
5. Adapt Google Colab-specific paths and Drive mounting commands to your local environment.
6. Execute the notebook cells in order.

## Future Improvements

- Automate the Machine Learning pipeline.
- Track experiments and model versions.
- Create a prediction API.
- Develop a web application.
- Monitor model performance and data drift.
- Implement CI/CD using GitHub Actions.

---

**Project Focus:** Bank Marketing Classification and MLOps  
**Programming Language:** Python  
**Environment:** Google Colab and Visual Studio Code