# Sales Prediction - Simple Linear Regression

**Internship Provider:** MyDailyWork  
**Task:** #2 Sales Prediction  
**Description:** Build a simple linear regression model to predict car purchase amounts based on customer attributes.

---

## Task Overview

This project demonstrates fundamental machine learning concepts using simple linear regression to predict car purchase amounts from the car purchasing dataset.

### Main Task
Develop and train a linear regression model to predict `Car Purchase Amount` from customer financial attributes.

### Subtasks
1. **Data Loading & Exploration** - Load the car purchasing dataset with proper encoding
2. **Data Preprocessing** - Rename columns to standard advertising dataset format (TV, Radio, Newspaper, Sales)
3. **Exploratory Data Analysis** - Understand relationships between features and target variable
4. **Model Training** - Build simple linear regression model
5. **Model Evaluation** - Assess performance using appropriate metrics
6. **Visualization** - Plot relationships and model fit

---

## Milestones & Progress

| # | Milestone | Status | Subtasks |
|---|-----------|--------|----------|
| 1 | Data Setup | ✅ Complete | Load CSV with encoding="latin1", rename columns |
| 2 | EDA | ✅ Complete | Analyze data shape, statistics, correlations |
| 3 | Model Building | 🔄 In Progress | Train linear regression, evaluate metrics |
| 4 | Visualization | ⏳ Pending | Create regression plots, residual analysis |
| 5 | Documentation | ✅ Complete | Add explanations and conclusions |

---

## Project Files

| File | Purpose |
|------|---------|
| `sales-prediction-simple-linear-regression.ipynb` | Main Jupyter notebook with analysis and model |
| `car_purchasing.csv` | Dataset containing customer attributes and purchase amounts |
| `requirements.txt` | Python package dependencies |
| `.gitignore` | Git ignore configuration |
| `README.md` | This file |

---

## Dataset Information

**File:** `car_purchasing.csv`  
**Encoding:** latin1 (required for proper reading)  
**Original Columns:** annual Salary, credit card debt, net worth, car purchase amount  
**Mapped Columns:** TV, Radio, Newspaper, Sales (for standardization)

---

## Requirements

Install dependencies using:

```bash
pip install -r requirements.txt
```

**Required packages:**
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

---

## How to Run

1. **Set up environment:**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. **Open and run the notebook:**
   ```bash
   jupyter notebook sales-prediction-simple-linear-regression.ipynb
   ```

3. **Execute all cells** to generate the trained model and visualizations.

---

## Key Features

- **Simple Linear Regression:** One predictor variable predicting car purchase amount
- **Data Encoding Handling:** Proper handling of latin1 encoded CSV files
- **Feature Mapping:** Standardized column naming for consistency
- **Visualization:** Scatter plots and regression line plots
- **Metrics:** R², MAE, RMSE for model evaluation

---

## Notes

- The notebook uses `encoding="latin1"` when reading the CSV to handle special characters
- Columns are renamed for compatibility with standard advertising dataset workflow
- This is a foundational project for learning linear regression concepts
