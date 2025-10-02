# House Price Prediction

A machine learning project for predicting house prices using various features such as area, bedrooms, bathrooms, amenities, and location characteristics.

## 📋 Project Overview

This project implements a comprehensive house price prediction system using regression algorithms. The model analyzes various housing features to predict property prices accurately.

## 🏠 Dataset Information

The dataset contains **545 records** with **13 features**:

### Numerical Features:
- `price`: Target variable - House price
- `area`: Total area of the property
- `bedrooms`: Number of bedrooms
- `bathrooms`: Number of bathrooms
- `stories`: Number of stories/floors
- `parking`: Number of parking spaces

### Categorical Features:
- `mainroad`: Connectivity to main road (yes/no)
- `guestroom`: Presence of guest room (yes/no)
- `basement`: Presence of basement (yes/no)
- `hotwaterheating`: Hot water heating availability (yes/no)
- `airconditioning`: Air conditioning availability (yes/no)
- `prefarea`: Preferred area location (yes/no)
- `furnishingstatus`: Furnishing status (furnished/semi-furnished/unfurnished)

## 📊 Exploratory Data Analysis

### Key Insights:
- **Price Distribution**: Right-skewed distribution with most houses in lower price ranges
- **Area Distribution**: Varied property sizes with some outliers in larger areas
- **Data Quality**: No missing values or duplicates detected
- **Feature Statistics**: Comprehensive statistical summary of all numerical features

### Visualizations:
- Distribution plots for price and area
- Statistical summaries for both numerical and categorical variables

## 🔧 Technologies Used

- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Scikit-learn** - Machine learning algorithms and preprocessing

## 📈 Model Implementation
### Data Preprocessing:
- **Label Encoding**: Converted categorical variables to numerical format
- **Feature Scaling**: Standardized numerical features using StandardScaler
**T- rain-Test Split**: 80-20 split for model training and evaluation

### Algorithms Used:
- Linear Regression
- Ridge Regression (with regularization)

### Evaluation Metrics:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R-squared Score (R²)

## 🔍 Key Findings
### Data Characteristics:
- **Price range**: 1.75M to 13.3M units
- **Area range**: 1,650 to 16,200 sq. units
- **Most common furnishing status**: Semi-furnished
- Majority of properties have main road connectivity

## Model Performance:
The models demonstrate good predictive capability for house prices based on the selected features. Further hyperparameter tuning and feature engineering could enhance performance.

## 🎯 Business Applications
- **Real Estate Valuation**: Accurate price estimation for properties
- **Investment Analysis**: Support investment decisions in real estate
- **Market Analysis**: Understand factors influencing property prices
- **Loan Approval**: Assist financial institutions in property valuation