![Vinay Arige, AI Data Engineer. Raw data to clean pipelines to trusted tables to AI answers.](assets/header.svg)

I'm a data engineer in New Jersey with **5 years of experience**. I turn messy data into clean, tested tables, then build AI tools that answer questions from them in plain English.

**Open to:** AI data engineer and data engineer roles in NYC and NJ.

![20M+ rows of real public data processed, 16 of 16 AI test questions correct, $41M sales overcount caught, 75x faster data loading](assets/stats.svg)

## AI I've built on real data

| What it does | How I know it works |
|:--|:--|
| **Ask a database in plain English.** A local AI model writes the SQL for [Iowa retail sales](https://github.com/arige2/iowa-retail-sales-pipeline) and [NY hospital costs](https://github.com/arige2/ny-hospital-cost-variation). | **16 of 16** test questions correct, and it can only read data, never change it. |
| **Ask about bail law.** A [RAG assistant](https://github.com/arige2/ct-pretrial-detention-pipeline) finds the right part of Connecticut law and cites it. | **103** searchable passages, with **6** tests that check it finds the right section. |
| **Connect data to Claude.** An [MCP server](https://github.com/arige2/higher-education-india-usa) lets AI look up 76,618 colleges and schools. | **110** automated tests. |
| **Predict school absenteeism.** A [machine learning model](https://github.com/arige2/nj-chronic-absenteeism-early-warning) ranks which NJ schools need help first. | **0.963** ROC AUC on a year it had not seen, plus a fairness check. |

## Projects and results

| Result | Project | Built with |
|:--|:--|:--|
| **416 schools** flagged early | **[NJ Absenteeism Early Warning](https://github.com/arige2/nj-chronic-absenteeism-early-warning)**<br>Predicts which New Jersey schools are likely to have high absenteeism in 2025-26. | Databricks, MLflow, XGBoost, Tableau |
| **2.1M hospital stays** compared | **[NY Hospital Cost Variation](https://github.com/arige2/ny-hospital-cost-variation)**<br>Ranks 179 hospitals. After adjusting for patient mix, costs ran from 0.2x to 2.3x the expected level. | Snowflake, dbt, Airflow, Power BI |
| **2.5M jail records** analyzed | **[CT Pretrial Detention](https://github.com/arige2/ct-pretrial-detention-pipeline)**<br>Found 43 people who may be stuck in jail because of a bond of $5,000 or less. | Azure Data Factory, Kafka, dbt, RAG |
| **$41M overcount** caught | **[Iowa Retail Sales](https://github.com/arige2/iowa-retail-sales-pipeline)**<br>Removed 554,077 duplicate rows that had doubled one month's sales from $41.6M to $83M. | PostgreSQL, dbt, Airflow, GraphQL |
| **10.5M taxi trips** modeled | **[NYC Taxi Star Schema](https://github.com/arige2/nyc-taxi-star-schema)**<br>Filters out 586,183 bad rows and rebuilds everything in 4 min 20 s. | PostgreSQL, Docker, SQL, Metabase |
| **76,618 institutions** combined | **[India + USA Higher Education](https://github.com/arige2/higher-education-india-usa)**<br>One clean dataset from government sources, with 120 automated tests. | Python, pandas, MCP, GitHub Actions |

## See the dashboards

| NJ schools at risk ([open live](https://public.tableau.com/views/NJChronicAbsenteeismEarlyWarning/NJAbsenteeismDashboard)) | Iowa retail sales |
|:-:|:-:|
| [![NJ absenteeism dashboard in Tableau](https://raw.githubusercontent.com/arige2/nj-chronic-absenteeism-early-warning/main/docs/images/37_tableau_dashboard_final.png)](https://public.tableau.com/views/NJChronicAbsenteeismEarlyWarning/NJAbsenteeismDashboard) | [![Iowa retail sales dashboard in Metabase](https://raw.githubusercontent.com/arige2/iowa-retail-sales-pipeline/main/docs/images/metabase_dashboard.png)](https://github.com/arige2/iowa-retail-sales-pipeline) |

## What's next

- **In progress: Bank Payment Alerts.** Cleans 5 million simulated payments to help a bank decide when to raise an alert. *Databricks, SQL, Genie Code*
- **Next: NY Nursing Home Staffing.** Checks which homes appear to fall below the state's minimum staffing level. *AWS, Terraform, Databricks*
- **Next: NY/NJ Grocery Prices and Recalls.** Tracks how long wholesale price drops take to reach shoppers. *AWS, Databricks, LangGraph*

## Tools

**AI and machine learning**

![LLMs](https://img.shields.io/badge/LLMs-1E1B4B?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-1E1B4B?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-1E1B4B?style=for-the-badge&logo=modelcontextprotocol&logoColor=FFFFFF)
![Ollama](https://img.shields.io/badge/Ollama-1E1B4B?style=for-the-badge&logo=ollama&logoColor=FFFFFF)
![MLflow](https://img.shields.io/badge/MLflow-1E1B4B?style=for-the-badge&logo=mlflow&logoColor=0194E2)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1E1B4B?style=for-the-badge&logo=scikitlearn&logoColor=F7931E)
![XGBoost](https://img.shields.io/badge/XGBoost-1E1B4B?style=for-the-badge)

**Data engineering**

![Python](https://img.shields.io/badge/Python-1E1B4B?style=for-the-badge&logo=python&logoColor=4B8BBE)
![SQL](https://img.shields.io/badge/SQL-1E1B4B?style=for-the-badge)
![dbt](https://img.shields.io/badge/dbt-1E1B4B?style=for-the-badge)
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-1E1B4B?style=for-the-badge&logo=apacheairflow&logoColor=017CEE)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-1E1B4B?style=for-the-badge&logo=apachespark&logoColor=E25A1C)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-1E1B4B?style=for-the-badge&logo=apachekafka&logoColor=FFFFFF)
![pandas](https://img.shields.io/badge/pandas-1E1B4B?style=for-the-badge&logo=pandas&logoColor=FFFFFF)

**Platforms**

![Databricks](https://img.shields.io/badge/Databricks-1E1B4B?style=for-the-badge&logo=databricks&logoColor=FF3621)
![Snowflake](https://img.shields.io/badge/Snowflake-1E1B4B?style=for-the-badge&logo=snowflake&logoColor=29B5E8)
![Azure](https://img.shields.io/badge/Azure-1E1B4B?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1E1B4B?style=for-the-badge&logo=postgresql&logoColor=699ECA)
![Docker](https://img.shields.io/badge/Docker-1E1B4B?style=for-the-badge&logo=docker&logoColor=2496ED)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1E1B4B?style=for-the-badge&logo=githubactions&logoColor=2088FF)

**APIs and dashboards**

![FastAPI](https://img.shields.io/badge/FastAPI-1E1B4B?style=for-the-badge&logo=fastapi&logoColor=009688)
![GraphQL](https://img.shields.io/badge/GraphQL-1E1B4B?style=for-the-badge&logo=graphql&logoColor=E10098)
![Power BI](https://img.shields.io/badge/Power_BI-1E1B4B?style=for-the-badge)
![Tableau](https://img.shields.io/badge/Tableau-1E1B4B?style=for-the-badge)

## Contact

[LinkedIn](https://linkedin.com/in/vinay-arige-a18327144)
