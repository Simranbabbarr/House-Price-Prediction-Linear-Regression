# House Price Prediction using Linear Regression

This is my first machine learning project. The goal of this project was to understand the complete workflow of building a regression model rather than just training a model.

I used the California Housing dataset available in Scikit-learn and built a Linear Regression model to predict house prices.

## What I learned

While working on this project, I learned how to:

- Load datasets using Scikit-learn
- Perform basic Exploratory Data Analysis (EDA)
- Split data into training and testing sets
- Apply feature scaling using StandardScaler
- Train a Linear Regression model
- Make predictions on unseen data
- Evaluate the model using different metrics
- Save the trained model using Pickle

## Dataset

The project uses the **California Housing Dataset** provided by Scikit-learn.

It contains information such as:

- Median Income
- House Age
- Average Rooms
- Average Bedrooms
- Population
- Average Occupancy
- Latitude
- Longitude

Target Variable:
- Median House Value

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle

## Model Evaluation

The model was evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score
- Adjusted R² Score

## Files

```
House-Price-Prediction-Linear-Regression/
│
├── House_Price_Prediction_Linear_Regression.ipynb
├── model.pkl
├── requirements.txt
└── README.md
```

## Future Improvements

This is my first regression project, and I plan to improve it by:

- Trying Ridge and Lasso Regression
- Performing feature engineering

  ## Project Updates

The project has been extended to include regularization techniques:

- Ridge Regression (L2)
- Lasso Regression (L1)

These models are compared with Linear Regression to study the effect of regularization on model performance.

## Note

This project is part of my machine learning learning journey. As I continue learning, I'll keep updating this repository with better techniques and improvements.

If you have any suggestions or feedback, feel free to share them.
