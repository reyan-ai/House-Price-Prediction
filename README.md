# House Price Prediction

## About the Project

This is a Machine Learning project that predicts house prices using the Linear Regression algorithm.

The model uses different house features such as area, number of bedrooms, bathrooms, stories, and other facilities to estimate the house price.

I built this project using Python and Scikit-learn.

## Dataset

The project uses `Housing.csv`.

The dataset contains information about houses, including:

- Area
- Bedrooms
- Bathrooms
- Stories
- Main Road
- Guestroom
- Basement
- Hot Water Heating
- Air Conditioning
- Price

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Steps

1. Importing required libraries
2. Loading and exploring the dataset
3. Data visualization and analysis (EDA)
4. Checking missing values and duplicates
5. Detecting outliers using the IQR method
6. Selecting input features and target variable
7. Data preprocessing using StandardScaler and OneHotEncoder
8. Splitting data into training and testing sets
9. Training the Linear Regression model
10. Predicting house prices
11. Evaluating model performance

## Model Evaluation

The model is evaluated using the following metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

**R² Score: 0.605**

The model explains approximately 60.5% of the variation in house prices on the test data.

## Project Files

- `House_Pridiction.ipynb` – Jupyter Notebook containing the complete code.
- `Housing.csv` – Dataset used for training and testing.

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Run the cells step by step.

## Install Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Future Improvements

- Try other regression algorithms.
- Improve model performance.
- Include more house features.
- Explore additional data for better predictions.

## Author

**Reyan Ur Rehman**

BS Artificial Intelligence Student

GitHub: [Your GitHub Profile](https://github.com/your-username)
