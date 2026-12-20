
# Healthcare Insurance Claims and Fraud Risk Analysis Using Apache Hive

## Project Overview

This project explores healthcare insurance claims using Apache Hive and Hadoop Distributed File System (HDFS). The objective is to analyze healthcare billing patterns, identify potential fraud risk indicators, and examine distributed SQL execution plans.

This project is part of the DSC650 Big Data course at Bellevue University.

## Dataset

- Dataset: QM Synthetic Healthcare Claims Fraud - Free Sample
- Creator: QuailModel (quailrobot)
- Source: https://huggingface.co/datasets/quailrobot/health-claims-v1-sample
- Records: 65,190
- Columns: 10
- Format: CSV
- Original file: claims_sample.csv
- Repository file: healthcare_claims.csv

The original dataset has been renamed for this project.

## Analytical Objectives

1. Analyze healthcare billing amounts across procedure categories.
2. Examine fraud rates across diagnosis groups.
3. Identify providers with elevated rates of claims labeled as fraudulent.
4. Evaluate Hive query execution plans using EXPLAIN.

## Technologies

- Google Cloud Compute Engine
- Docker
- Apache Hadoop
- HDFS
- Apache Hive
- HiveQL
- Apache Tez
- Apache YARN

## Data Dictionary

| Column | Description |
|---|---|
| claim_id | Unique claim identifier |
| provider_id | Healthcare provider identifier |
| patient_id | Synthetic patient identifier |
| service_date | Date of healthcare service |
| procedure_category | Healthcare procedure category |
| severity | Severity level |
| diagnosis_group | Diagnosis category |
| billed_amount | Billed amount in USD |
| fraud_scheme | Simulated fraud category |
| is_fraud | Binary fraud indicator |

## Data License and Attribution

The dataset was created by QuailModel and is distributed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license (CC BY-NC-SA 4.0).

Original source:
https://huggingface.co/datasets/quailrobot/health-claims-v1-sample

License:
https://creativecommons.org/licenses/by-nc-sa/4.0/

The dataset is used for non-commercial educational purposes.

## Limitations

The dataset is fully synthetic and does not contain real patient records. Analytical findings are intended for educational purposes and should not be interpreted as evidence of actual healthcare fraud or real-world clinical outcomes.
