#  House Price Prediction using Machine Learning

This project is completed as part of the **AI/ML Engineering Internship at DevelopersHub Corporation**.

---

##  Objective

The objective of this task is to build a machine learning model that predicts house prices based on property features such as size, number of bedrooms, bathrooms, and other related attributes.

---

##  Dataset Used

- **House Price Prediction Dataset** (from Kaggle)
- The dataset contains information about house features and their corresponding prices.

### Key Features:
- Bedrooms
- Bathrooms
- Square footage (living area, lot, basement)
- Floors
- Waterfront view
- Condition of the house
- Year built and renovated

---

##  Data Preprocessing

The following preprocessing steps were applied:

- Removed non-numeric and irrelevant columns such as:
  - `date`
  - `street`
  - `city`
  - `statezip`
  - `country`
- Separated target variable (`price`) from features
- Applied **Standard Scaling** to normalize numerical features

---

##  Exploratory Data Analysis (EDA)

- Checked data distribution and feature types
- Identified presence of outliers in house prices
- Visualized actual vs predicted house prices using scatter plots

---

##  Model Used

- **Linear Regression**
- The model was trained using scaled numerical features to predict house prices.

---

##  Model Evaluation

The model was evaluated using the following regression metrics:

- **Mean Absolute Error (MAE)**
- **Root Mean Squared Error (RMSE)**

These metrics help measure how close the predicted house prices are to the actual prices.

---

##  Visualization

- A scatter plot of **Actual vs Predicted House Prices** was created.
- The model performs well for low to mid-range house prices.
- The model underestimates prices for high-value houses due to outliers and the linear nature of the model.

---

##  Key Insights

- Square footage and number of rooms have a strong impact on house prices.
- Linear Regression provides reasonable predictions but struggles with very expensive houses.
- Feature scaling improves model performance.

---

##  Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

##  Author

**Ali Raza**  
AI/ML Engineering Intern  
DevelopersHub Corporation
