# Customer Churn Prediction

Exploring why telecom customers leave, and building a simple model to predict churn
before it happens.

## Why I chose this dataset

After working on an EDA-only project (credit card fraud detection), I wanted to take
the natural next step: building a real classification model and learning how to
handle categorical features properly. Customer churn is one of the most common
real-world business problems in data science, and this dataset is a well-known
benchmark for practicing exactly that.

## Dataset

- **Source:** [Telco Customer Churn (IBM), via Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- 7,043 customers, 21 columns covering demographics, account details, and the
  services each customer is subscribed to
- **Target:** `Churn` -- whether the customer left within the last month (Yes/No)

**Note:** The CSV is not included in this repo. Download it from the Kaggle link
above and place it at `data/WA_Fn-UseC_-Telco-Customer-Churn.csv` before running
the notebook.

## Project structure

```
customer-churn-prediction/
├── README.md
├── requirements.txt
├── data/                  # CSV goes here (not committed)
├── notebooks/
│   └── eda.ipynb
└── images/                # saved plots
```

## How to run

```bash
git clone <your-repo-url>
cd customer-churn-prediction
pip install -r requirements.txt
# Download the CSV from Kaggle and place it in data/
jupyter notebook notebooks/eda.ipynb
```

## Approach

1. Data cleaning -- fix the `TotalCharges` column (stored as text with blank values)
2. EDA -- overall churn rate, churn by contract type, tenure, and monthly charges
3. Encoding -- convert categorical (text) columns into numeric form using one-hot encoding
4. Train/test split -- 80/20, stratified to preserve the churn ratio in both sets
5. Model -- logistic regression as a simple, interpretable baseline
6. Evaluation -- precision, recall, and confusion matrix (not just accuracy)
7. Feature importance -- which factors most increase or decrease churn risk

## Key Findings

*(To be filled in after running the notebook -- see Section 11 of `eda.ipynb`)*

- Finding 1
- Finding 2
- Finding 3

## Tools used

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

## Acknowledgements

Dataset originally published by IBM as part of their Cognos Analytics sample data,
made available on Kaggle by user blastchar.
