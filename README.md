# 📉 Customer Churn Analysis & Retention Strategy

An end-to-end data analytics project that analyses customer churn for a telecom company, predicts which customers are likely to leave, and presents the findings in an interactive **Streamlit dashboard** to support retention decisions.

---

## 📌 Project Overview

Customer churn (customers leaving the service) directly hurts revenue. This project:

- Explores the **IBM Telco Customer Churn** dataset to understand why customers leave
- Identifies the key factors linked to churn (contract type, tenure, charges, services, etc.)
- Generates churn predictions for each customer
- Visualises everything in an interactive dashboard
- Suggests data-backed **retention strategies** for high-risk customers

---

## 🛠️ Tech Stack

| Area | Tools |
|------|-------|
| Language | Python |
| Data handling | Pandas, NumPy |
| Visualisation | Plotly / Matplotlib / Seaborn |
| Dashboard | Streamlit |
| Machine Learning | Scikit-learn |
| Notebook | Jupyter |

---

## 📂 Project Structure

```
Customer_Churn_Analysis-Retention_Strategy/
│
├── dashboard.py              # Streamlit dashboard
├── data/                     # Raw Telco churn dataset (CSV)
├── notebooks/                # EDA and model building notebooks
├── output/
│   └── churn_predictions.csv # Model predictions used by the dashboard
├── requirements.txt          # Python dependencies
└── README.md
```

> Adjust folder names above to match your repository.

---

## 📊 Key Features

- **KPI summary:** total customers, churned customers, churn rate
- **Churn breakdown:** by contract type, tenure, payment method, internet service and more
- **Customer risk view:** list of customers with their predicted churn status
- **Interactive filters:** explore churn across different customer segments
- **Retention insights:** recommendations based on the patterns found

---

## 🔍 Key Insights

*(Replace with your actual findings.)*

- Customers on **month-to-month contracts** churn the most
- **New customers** (low tenure) are at the highest risk
- **High monthly charges** are linked with higher churn
- Long-term contracts and add-on services (e.g. tech support) improve retention

---

## 🚀 How to Run Locally

**1. Clone the repository**
```bash
git clone https://github.com/gawadeomkar0516/Customer_Churn_Analysis-Retention_Strategy.git
cd Customer_Churn_Analysis-Retention_Strategy
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Run the dashboard**
```bash
streamlit run dashboard.py
```

The app opens at `http://localhost:8501`.

> ⚠️ Run the app with `streamlit run`, not `python dashboard.py`. Also make sure `output/churn_predictions.csv` exists, otherwise the dashboard will show a file-not-found error.

---

## 💡 Retention Strategy Recommendations

- Offer discounts or incentives to move month-to-month customers to 1–2 year contracts
- Run onboarding and engagement programs for new customers in their first months
- Review pricing for high-charge customers who are at risk
- Promote add-on services (online security, tech support) that improve stickiness

---

## 👤 Author

**Omkar Gawade**
Data Analyst | Python • SQL • Power BI • Streamlit

https://github.com/gawadeomkar0516/Customer-Churn-Analysis-Retention-Strategy
