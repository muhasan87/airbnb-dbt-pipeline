# **Airbnb Data Pipeline (AWS S3 + Snowflake + dbt)**

## 📌 **Overview**

Built an **end-to-end data pipeline** that ingests raw Airbnb data from **AWS S3** into **Snowflake**, and transforms it using **dbt** into structured analytics layers (**Bronze → Silver → Gold**).

The project supports both a **One Big Table (OBT)** and a **Star Schema (Fact & Dimensions)** for analysis.

---

## 🛠️ **Tech Stack**
- **AWS S3** – raw data storage  
- **Snowflake** – cloud data warehouse  
- **dbt** – data transformation & modeling  
- **SQL + Jinja** – transformation logic  
- **Git/GitHub** – version control  

---

## ⚙️ **Pipeline**
- **Ingestion:** Loaded CSV data from **S3 → Snowflake (STAGING)** using **COPY INTO**  
- **Bronze:** Built **incremental models** for raw data (**bookings, listings, hosts**)  
- **Silver:** Applied **data cleaning** + **feature engineering** (e.g. price tags, response quality)  
- **Gold:**
  - **OBT:** Joined datasets into a **denormalised analytics table**  
  - **Star Schema:** Created **fact + dimension tables**  
  - Used **dbt snapshots (SCD Type 2)** for **historical tracking**  

---

## 🚀 **Key Features**
- **Incremental pipelines** for efficient data loading  
- **Reusable macros** for transformation logic  
- **Metadata-driven SQL (Jinja)** for dynamic joins  
- **Dimensional modelling (Fact & Dimensions)**  
- **Historical data tracking** using snapshots  

---

## 📊 **Data Flow**

**AWS S3 → Snowflake (STAGING) → Bronze → Silver → Gold**

**Gold layer outputs:**
- **OBT (One Big Table)**  
- **Star Schema (Fact + Dimension tables)**  

---

## 📸 Project Screenshots

### 1. AWS S3
![S3](docs/01_AWS_s3.png)

### 2. Snowflake Overview
![Snowflake](docs/02_Snowflake_side_panel.png)

### 3. STAGING Layer
![Staging](docs/03_Staging_example.png)

### 4. Bronze Layer
![Bronze](docs/04_Bronze_example.png)

### 5. Silver Layer
![Silver](docs/05_Silver_example.png)

### 6. Gold Layer
![Gold](docs/06_Gold_Fact_table.png)