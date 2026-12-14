Project Overview
                     This project focuses on predicting sales using Machine Learning. It uses the Sample Superstore dataset to analyze the relationship between product quantity, discount, and sales.

A Linear Regression model is used to predict sales based on the given input features.

 Objectives
- To understand and analyze the Superstore dataset.
- To identify input features for sales prediction.
- To train a Linear Regression model.
- To predict sales values.
- To evaluate model performance.

 Dataset
Dataset Name: Sample - Superstore.csv

- Total Records: 9,994
- Total Columns: 21
- Target Variable: Sales
- Input Features:
  - Quantity
  - Discount

 Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

 Machine Learning Algorithm
Linear Regression

Linear Regression is a supervised machine learning algorithm used to predict continuous numerical values.

In this project:
- Input: Quantity and Discount
- Output: Predicted Sales

 Project Workflow
1. Import required Python libraries.
2. Load the Superstore dataset.
3. Check dataset shape, columns, and data types.
4. Select input and target variables.
5. Split the dataset into training and testing data.
6. Train the Linear Regression model.
7. Predict sales values.
8. Evaluate the model using MAE and R² Score.

Model Evaluation
The model performance is evaluated using:

- Mean Absolute Error (MAE)
- R² Score

 Project Structure

text
Superstore-Sales-Prediction/
│
├── Sample - Superstore.csv
├── week 1.ipynb
└── README.md

 How to Run the Project

1. Download or clone this repository.
2. Open the notebook using Jupyter Notebook or Google Colab.
3. Upload the `Sample - Superstore.csv` dataset.
4. Install the required libraries if needed:

bash
pip install pandas numpy matplotlib scikit-learn


5. Run all notebook cells.
6. View the actual and predicted sales results.

 Conclusion
This project demonstrates how Machine Learning can be used for sales prediction. The Linear Regression algorithm helps predict sales using quantity and discount as input features.


