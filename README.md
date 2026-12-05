# University Hostel Food Demand Prediction – MLOps

## Project Overview
This project uses Machine Learning and MLOps concepts to predict the number of meals required in a university hostel.

It considers factors such as:
- Day of the week
- Meal type (Breakfast, Lunch, Dinner)
- Number of registered students
- Exam period
- Weather conditions

The system helps hostel management estimate food requirements and reduce food wastage.

##  Objectives
- Generate synthetic hostel food demand datasets.
- Perform data preprocessing and feature engineering.
- Train and compare Linear Regression and Ridge Regression models.
- Evaluate model performance using MAE, RMSE, and R².
- Save the trained model.
- Deploy the prediction model using FastAPI.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- FastAPI
- Uvicorn
- Joblib
- Google Colab / Jupyter Notebook

## Dataset Description
Two datasets are generated:

- **V1:** Regular academic days – 300 records.
- **V2:** Exam period days – 120 records.

After splitting:
- V1 training records: 240
- V2 training records: 96
- Held-out test records: 84

## Project Workflow
1. Synthetic Data Generation
2. Data Preprocessing
3. Feature Engineering
4. Model Training
5. Model Evaluation
6. Workflow Automation
7. Model Saving
8. FastAPI Deployment
9. Meal Demand Prediction

##  Machine Learning Models
- Linear Regression – Baseline model.
- Ridge Regression – Evolved model trained using combined V1 and V2 training data.

## Model Performance

| Metric | Linear Regression | Ridge Regression |
|---|---:|---:|
| MAE | 25.35 | 30.46 |
| RMSE | 30.89 | 36.71 |
| R² Score | 0.97 | 0.96 |
| Exam MAE | 32.47 | 28.27 |

Ridge Regression is selected for production prediction because it performs better during exam periods.

## API Deployment

The model is deployed using FastAPI.

**Available endpoints:**

- `GET /health` – Checks API and model status.
- `POST /predict` – Predicts the required number of meals.

**Example prediction results:**
- Regular weekday breakfast: 755 meals.
- Exam weekend dinner: 722 meals.

## How to Run the Project

**1. Install the required libraries**

```bash
pip install numpy pandas scikit-learn fastapi uvicorn joblib requests
```

**2. Run the notebook**

Execute `MLops_External.ipynb` to generate the datasets, train the model, and create the API files and model artifacts.

**3. Start the FastAPI server**

```bash
uvicorn app:app --reload
```

**4. Open the API documentation**

```text
http://127.0.0.1:8000/docs
```

Use the `/predict` endpoint to enter input values and get meal demand predictions.

## Future Enhancements
- Integrate real-time hostel attendance data.
- Use real weather information.
- Implement complete automated MLOps pipelines.
- Add model monitoring and performance tracking.
- Develop a user-friendly dashboard.

## Conclusion
The University Hostel Food Demand Prediction project demonstrates how machine learning can estimate hostel meal requirements. It combines data generation, feature engineering, model evaluation, model saving, and API deployment to support better food planning and reduce wastage.

---
**Project Type:** Machine Learning / MLOps  
**Domain:** Education and Food Management
