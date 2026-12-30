# Customer Retention & Churn Risk Analytics

An end-to-end Machine Learning and Business Intelligence project focused on identifying customers likely to churn, analyzing customer retention patterns, and generating actionable insights to support data-driven retention strategies.

The project combines Python-based data analysis, predictive machine learning, an interactive Streamlit dashboard, and Power BI reporting to help businesses understand customer behavior and proactively identify revenue at risk.

## Project Overview

Customer churn directly impacts business revenue and long-term growth. Retaining existing customers is often more cost-effective than acquiring new ones.

This project analyzes customer data to:
- Understand customer churn patterns and contributing factors.
- Build a Machine Learning model to predict customer churn probability.
- Classify customers into Low, Medium, and High churn-risk categories.
- Identify high-risk customers for targeted retention campaigns.
- Analyze revenue at risk and generate actionable business insights.

## Key Features

### 1. Exploratory Data Analysis
- Analyze customer demographics and service usage.
- Explore relationships between customer attributes and churn.
- Identify patterns across contract types, internet services, and technical support.
- Visualize customer behavior and churn distribution.

### 2. Machine Learning
- Data preprocessing and categorical encoding.
- Feature scaling and model training.
- Churn probability prediction using a classification model.
- Customer risk segmentation based on predicted churn probability.

### 3. Interactive Streamlit Dashboard

The dashboard provides an interactive interface for exploring customer churn and retention insights.

**Key Dashboard Metrics:**
- Total Customers
- Churned Customers
- Overall Churn Rate
- Monthly Revenue at Risk

**Visualizations and Analysis:**
- Customer Churn Distribution
- Churn Rate by Contract Type
- Customer Risk Level Breakdown
- High-Risk Customer Identification
- Dynamic filtering by Gender, Contract Type, and Internet Service

### 4. Retention Insights

The application automatically identifies:
- Contract types associated with higher churn.
- Internet service categories with higher churn rates.
- Churn patterns among customers without technical support.
- High-risk customers and their associated monthly revenue exposure.

### 5. Power BI Reporting
Includes a Power BI dashboard (`BeenWorking.pbix`) for business intelligence and visual exploration of customer churn data.

## Tech Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Visualization | Matplotlib |
| Interactive Dashboard | Streamlit |
| Business Intelligence | Microsoft Power BI |
| Data Storage | CSV |
| Model Persistence | Pickle |
| Development | Jupyter Notebook |

## Project Structure

```text
Customer-Retention-Churn-Risk-Analytics/
│
├── Customer_Churn_Analysis.ipynb  # EDA, preprocessing and ML workflow
├── app.py                         # Streamlit dashboard
├── customer_churn_data.csv        # Customer dataset
├── BeenWorking.pbix               # Power BI dashboard
├── requirements.txt               # Python dependencies
│
├── model.pickle                   # Trained ML model (generated)
├── scaler.pickle                  # Feature scaler (generated)
└── encoders.pickle                # Categorical encoders (generated)
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Prakhar3518/Customer-Retention-Churn-Risk-Analytics.git

cd Customer-Retention-Churn-Risk-Analytics
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Generate Machine Learning Artifacts

Open and execute all relevant cells in:

```text
Customer_Churn_Analysis.ipynb
```

This notebook contains the analysis and model training workflow. Ensure the trained model and preprocessing artifacts are saved as:

- `model.pickle`
- `scaler.pickle`
- `encoders.pickle`

These files are required by the Streamlit application.

### 5. Run the Streamlit Dashboard

```bash
streamlit run app.py
```

The application will be available locally at:

```text
http://localhost:8501
```

## Business Impact

This project demonstrates how predictive analytics can help businesses move from reactive customer management to proactive retention strategies.

By identifying customers with a higher probability of churn, businesses can:
- Prioritize customer retention efforts.
- Develop targeted engagement campaigns.
- Improve customer experience and service quality.
- Monitor revenue exposure associated with potential churn.
- Make data-driven customer retention decisions.

## Future Improvements

- Experiment with additional classification algorithms.
- Perform hyperparameter tuning and model comparison.
- Add model evaluation metrics and explainability using SHAP.
- Introduce automated model retraining.
- Deploy the application to a cloud platform.
- Integrate real-time customer data for continuous churn monitoring.

---

**Developed by Prakhar Chaudhary**

[GitHub Profile](https://github.com/Prakhar3518)
