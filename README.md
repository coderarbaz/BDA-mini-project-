# E-Commerce Data Analytics Using Hive and MongoDB

**Student:** Md Arbaz Ahmad  
**Enrollment No.:** 25/SCA/MCAN/018  
**University:** Manav Rachna International Institute of Research and Studies  
**Dataset:** Brazilian Olist E-Commerce Dataset

## Project Overview
This project demonstrates an e-commerce data analytics workflow using Apache Hive and MongoDB. The Brazilian Olist e-commerce dataset is used to study order trends, customer geography, and payment methods.

## Objectives
- Load and validate the Olist orders dataset.
- Analyze monthly order trends.
- Analyze order distribution by customer state.
- Calculate recorded payment value by payment type.
- Compare equivalent analytical operations in Hive and MongoDB.

## Tools and Technologies
- Apache Hive
- Beeline
- MongoDB
- Docker
- Olist Brazilian E-Commerce CSV dataset

## Repository Structure
```text
Ecommerce_Data_Analytics/
├── README.md
├── Report.docx
├── Hive_Queries/
│   ├── 00_Query_Index.pdf
│   └── Individual Hive query PDFs
├── MongoDB_Queries/
│   ├── 00_Query_Index.pdf
│   └── Individual MongoDB query PDFs
└── Screenshots/
    └── README.md
```

## Main Analyses
1. Monthly order analysis.
2. State-wise order analysis using customer information.
3. Payment-type value analysis.
4. MongoDB aggregation and `$lookup` analysis.
5. Query comparison between Hive and MongoDB.

## Reported Project Results
- Orders table validation: **99,441 records**.
- November 2017 monthly orders: **7,544** (reported as matching in Hive and MongoDB).
- Top state by order count: **São Paulo (SP), 41,746 orders**.
- Largest recorded payment type by value: **Credit card, 12,542,084.19**.

These figures are the results documented in the project report and depend on the dataset files and loading process used.

## Query Files
- `Hive_Queries/` contains each Hive query in a separate PDF, plus an index.
- `MongoDB_Queries/` contains each MongoDB query in a separate PDF, plus an index.

## Screenshots
Add genuine screenshots from your own project execution to the `Screenshots/` folder. Suggested screenshots:
- Docker container / Hive service running.
- Beeline connection to Hive.
- Hive table creation and `SHOW TABLES`.
- Orders row-count validation.
- Hive monthly, state-wise, and payment query outputs.
- MongoDB collections and aggregation outputs.
- MongoDB index creation and query output.

**Note:** No screenshots have been fabricated or inserted. Upload your actual execution screenshots here so the repository evidence matches your work.

## Author
Md Arbaz Ahmad  
MCA  
Manav Rachna International Institute of Research and Studies
