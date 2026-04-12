Airbnb Data Pipeline (AWS S3 + Snowflake + dbt)

📌 Overview

Built an end-to-end data pipeline that ingests raw Airbnb data from AWS S3 into Snowflake, and transforms it using dbt into structured analytics layers (Bronze → Silver → Gold).

The project supports both a One Big Table (OBT) and a Star Schema (Fact & Dimensions) for analysis.

⸻

🛠️ Tech Stack
	•	AWS S3 – raw data storage
	•	Snowflake – cloud data warehouse
	•	dbt – data transformation & modeling
	•	SQL + Jinja – transformation logic
	•	Git/GitHub – version control

⸻

⚙️ Pipeline
	•	Ingestion: Loaded CSV data from S3 → Snowflake STAGING using COPY INTO
	•	Bronze: Built incremental models for raw data (bookings, listings, hosts)
	•	Silver: Applied data cleaning + feature engineering (e.g. price tags, response quality)
	•	Gold:
	•	OBT: Joined datasets into a denormalised analytics table
	•	Star Schema: Created fact + dimension tables
	•	Used dbt snapshots (SCD Type 2) for historical tracking

⸻

🚀 Key Features
	•	Incremental pipelines for efficient data loading
	•	Reusable macros for transformation logic
	•	Metadata-driven SQL (Jinja) for dynamic joins
	•	Dimensional modelling (Fact & Dimensions)
	•	Historical data tracking using snapshots

⸻

📊 Data Flow

AWS S3 → Snowflake (STAGING) → Bronze → Silver → Gold
                                                    ├── OBT
                                                    └── Star Schema