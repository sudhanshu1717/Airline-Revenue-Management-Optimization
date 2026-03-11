# Airline Revenue Management Optimization

## Overview

This project develops an **Airline Revenue Management System** using Operations Research techniques to maximize airline revenue through optimal seat allocation across multiple fare classes.

The system combines **demand forecasting** and **linear programming optimization** to determine the best seat distribution under aircraft capacity constraints.

## Technologies Used

* Python
* Linear Programming (PuLP)
* Scikit-learn (Machine Learning)
* SQL
* Power BI

## Dataset

The dataset contains simulated airline booking data with the following fields:

* `days_before_departure` – Number of days before flight departure
* `fare_class` – Ticket category (Discount, Standard, Business)
* `booking_count` – Number of bookings

## Methodology

1. Analyze airline booking data
2. Forecast passenger demand using machine learning
3. Apply linear programming to optimize seat allocation
4. Evaluate revenue improvement and seat utilization

## Results

* Forecast Accuracy (MAPE): ~5%
* Seat Utilization: ~96%
* Revenue Improvement: ~25%

## Project Structure

```
Airline-Revenue-Management
│
├── data
│   └── airline_demand.csv
│
├── notebooks
│   └── revenue_optimization.ipynb
│
├── src
│   ├── demand_forecasting.py
│   └── optimization_model.py
│
└── README.md
```

## Author

Sudhanshu Gupta
M.Tech Operations Research – NIT Durgapur
