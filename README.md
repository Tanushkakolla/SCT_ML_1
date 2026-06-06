# House Price Prediction 🏠

A Machine Learning project that predicts house rental prices in Hyderabad
based on property size, bathrooms, and balconies.

## Dataset
- Source: Kaggle - Hyderabad Housing Dataset
- Size: 9,539 cleaned records

## Features Used
- property_size (sqft)
- bathroom (count)
- balconies (count)

## Model
- Algorithm: Linear Regression
- R² Score: 0.52
- RMSE: ₹7,343

## Results
- Every extra sqft adds ₹8 to rent
- Every extra bathroom adds ₹4,614 to rent
- Every extra balcony adds ₹145 to rent

## Project Structure
house-price-prediction/
│
├── data/                   # Dataset and visualizations
├── models/                 # Saved ML model
├── notebooks/              # Jupyter notebooks
├── src/                    # Python scripts
├── README.md               # Project description
└── requirements.txt        # Required libraries

## How to Run
1. Clone the repository
2. Install dependencies: pip install -r requirements.txt
3. Open notebooks/house_price_prediction.ipynb
4. Run all cells