# Smart Water Allocation in Agriculture using Digital Twin and Explainable AI

An AI-driven smart irrigation framework that combines Digital Twin technology, Machine Learning, and Explainable AI (XAI) to optimize agricultural water allocation under varying environmental conditions.

## Overview

This project simulates intelligent irrigation management using real weather data from Tamil Nadu and synthetic agricultural datasets. The system predicts irrigation requirements using machine learning models and provides interpretable recommendations through SHAP-based explainability.

The framework also includes:
- Climate scenario analysis
- Water savings benchmarking
- Crop lifecycle simulation
- Soil moisture dynamics visualization
- Explainable irrigation recommendations

## Features

- Digital Twin simulation for smart agriculture
- Machine Learning-based irrigation prediction
- Explainable AI using SHAP
- Scenario analysis:
  - Drought
  - Normal
  - Wet conditions
- Water savings comparison with traditional irrigation
- 30-day and 90-day crop lifecycle simulations
- Visualization of irrigation and soil moisture dynamics
## Dataset Information

The datasets used in this project were not uploaded to GitHub due to file size limitations.

Required datasets:
- Tamilnadu_and_Puducherry_weather_2022_cleaned.csv
- smart_farming_2024.csv

Place both datasets inside the `data/` folder before running the notebooks.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib
- Jupyter Notebook

## Machine Learning Models

The following models were evaluated:

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

Performance metrics used:
- R² Score
- RMSE
- MAE

## Explainable AI

SHAP (SHapley Additive Explanations) was integrated to explain irrigation recommendations by identifying the contribution of:
- Temperature
- Rainfall
- Humidity
- Soil moisture
- Crop growth stage

## Project Structure

```text
data/           → Input datasets
notebooks/      → Jupyter notebooks
outputs/        → Generated graphs and simulation outputs
requirements.txt
README.md
```

## Results

The system demonstrates:
- Adaptive irrigation recommendations
- Improved water efficiency
- Reduced unnecessary irrigation
- Climate-aware irrigation planning
- Explainable decision-making for agriculture

## Future Improvements

- Real-time IoT sensor integration
- Streamlit deployment dashboard
- Reinforcement learning-based irrigation control
- Satellite/weather API integration
- Multi-crop support

## Author

Narmatha Shree P
M.Tech Computer Science and Engineering  
IndiaAI Fellowship Awardee