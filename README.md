# 🏠 House Price Prediction

A machine learning project to predict house prices using regression models. This project implements data exploration, preprocessing, and model building using popular Python libraries.

**Internship Project — Week 1**  
**Dataset Source:** [Housing Prices Dataset - Kaggle (yasserh)](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset Description](#dataset-description)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Methodology](#methodology)
- [Models Used](#models-used)
- [Key Findings](#key-findings)
- [Technologies & Libraries](#technologies--libraries)

---

## 🎯 Overview

This project builds predictive models to estimate house prices based on various features such as:
- Property size (area, bedrooms, bathrooms)
- Amenities (air conditioning, basement, hot water heating)
- Location factors (main road access, preferred area)
- Furnishing status

The analysis includes comprehensive data exploration, visualization, preprocessing, and model evaluation using both Linear Regression and Random Forest algorithms.

---

## 📊 Dataset Description

**File:** `Housing.csv`

### Features (13 columns):
| Feature | Type | Description |
|---------|------|-------------|
| `price` | Numeric | House price (target variable) |
| `area` | Numeric | Total area of the house in sq ft |
| `bedrooms` | Numeric | Number of bedrooms |
| `bathrooms` | Numeric | Number of bathrooms |
| `stories` | Numeric | Number of stories/floors |
| `mainroad` | Categorical | Proximity to main road (yes/no) |
| `guestroom` | Categorical | Has guest room (yes/no) |
| `basement` | Categorical | Has basement (yes/no) |
| `hotwaterheating` | Categorical | Has hot water heating (yes/no) |
| `airconditioning` | Categorical | Has air conditioning (yes/no) |
| `parking` | Numeric | Number of parking spaces |
| `prefarea` | Categorical | In preferred area (yes/no) |
| `furnishingstatus` | Categorical | Furnishing status (unfurnished/semi-furnished/furnished) |

**Dataset Statistics:**
- **Total Records:** 545 (rows)
- **Total Features:** 13 (columns)
- **Missing Values:** 0 (after cleaning)
- **Numeric Features:** 6
- **Categorical Features:** 7

---

## 📁 Project Structure

```
HousePricePrediction_RahulJangid/
├── README.md                 # Project documentation
├── analysis.ipynb           # Main Jupyter notebook with analysis
├── Housing.csv              # Dataset file
├── summary.pdf              # Project summary report
├── charts/                  # Output visualizations
│   ├── correlation_heatmap.png
│   ├── price_distribution.png
│   ├── feature_distributions.png
│   ├── model_comparison.png
│   └── ...
└── .venv/                   # Python virtual environment (optional)
```

---

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)

### Setup Steps

1. **Clone or download the project**
   ```bash
   cd HousePricePrediction_RahulJangid
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv .venv
   # On Windows:
   .venv\Scripts\activate
   # On macOS/Linux:
   source .venv/bin/activate
   ```

3. **Install required libraries**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

   Or install all at once:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter notebook
   ```

4. **Verify installation**
   ```bash
   python -c "import pandas; import sklearn; print('✅ All packages installed successfully!')"
   ```

---

## 📖 Usage

### Running the Analysis

1. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

2. **Open `analysis.ipynb`**
   - Click on `analysis.ipynb` in the Jupyter interface

3. **Execute cells sequentially**
   - Run cells from top to bottom using `Shift + Enter`
   - Or run all cells: `Cell → Run All`

### Notebook Sections

The notebook is organized into the following tasks:

**Task 1 — Data Loading & Exploration**
- Load dataset and display basic statistics
- Check data shape and types
- Identify missing values

**Task 2 — Data Cleaning**
- Handle missing values (median for numeric, mode for categorical)
- Remove duplicate rows
- Prepare data for analysis

**Task 3 — Exploratory Data Analysis (EDA)**
- Correlation analysis and heatmaps
- Feature distributions and visualizations
- Price distribution analysis
- Relationship between features and target price

**Task 4 — Data Preprocessing**
- Encode categorical variables
- Normalize/scale features
- Train-test split

**Task 5 — Model Building & Evaluation**
- Linear Regression model
- Random Forest Regressor
- Performance metrics (MAE, MSE, R² Score)
- Model comparison

---

## 🔬 Methodology

### 1. Data Exploration
- Analyzed dataset structure, types, and statistics
- Identified target and feature variables
- Checked for missing values and duplicates

### 2. Data Cleaning
- **Handled Missing Values:** Filled with median (numeric) and mode (categorical)
- **Removed Duplicates:** No duplicate rows found
- **Feature Engineering:** Encoded categorical variables (yes/no → 1/0, furnishing status → one-hot encoding)

### 3. Exploratory Data Analysis
- Generated correlation matrix to identify feature-price relationships
- Created visualizations for feature distributions
- Analyzed price distribution and outliers

### 4. Model Building
- **Preprocessed Data:** Applied feature scaling and train-test split (80-20)
- **Built Models:** Linear Regression and Random Forest
- **Evaluated Performance:** Calculated MAE, MSE, RMSE, and R² scores

### 5. Results & Insights
- Compared model performance
- Identified most important features
- Generated predictions and residual analysis

---

## 🤖 Models Used

### 1. Linear Regression
- **Algorithm:** Ordinary Least Squares (OLS)
- **Advantage:** Simple, interpretable, fast
- **Use Case:** Baseline model for comparison

### 2. Random Forest Regressor
- **Algorithm:** Ensemble of decision trees
- **Advantages:** Handles non-linearity, robust to outliers, captures feature interactions
- **Use Case:** Better performance on complex patterns

### Evaluation Metrics
- **Mean Absolute Error (MAE):** Average absolute difference between predicted and actual values
- **Mean Squared Error (MSE):** Average squared differences (penalizes large errors)
- **Root Mean Squared Error (RMSE):** Square root of MSE (same units as price)
- **R² Score:** Proportion of variance explained by the model (0-1, higher is better)

---

## 📈 Key Findings

*(To be updated after running the notebook)*

- Most important features for price prediction
- Model performance comparison
- Price range insights
- Correlation insights between features and price
- Model recommendations for production use

---

## 🛠️ Technologies & Libraries

### Languages
- **Python 3.x**

### Libraries
| Library | Purpose |
|---------|---------|
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computing |
| **Scikit-learn** | Machine learning algorithms |
| **Matplotlib** | Static data visualization |
| **Seaborn** | Statistical data visualization |
| **Jupyter** | Interactive notebooks |

---

## 📝 Notes

- The project uses a **train-test split of 80-20** for model evaluation
- **Feature scaling** is applied to improve model performance
- **Random seed** is set for reproducibility
- All visualizations are saved to the `charts/` directory

---

## 📧 Author

**Rahul Jangid**  
Machine Learning Internship - Xylofy Projects  
3rd Year University Student

---

## 📄 License

This project is for educational purposes. Dataset sourced from Kaggle.

---

## 🤝 Contributing

Feel free to extend this project by:
- Adding more advanced models (XGBoost, Neural Networks)
- Performing cross-validation
- Feature engineering and selection
- Hyperparameter tuning
- Deploying as a web application

---

**Last Updated:** 2026-06-21  
**Status:** Completed

---

*For questions or improvements, please refer to the project summary report: `summary.pdf`*
