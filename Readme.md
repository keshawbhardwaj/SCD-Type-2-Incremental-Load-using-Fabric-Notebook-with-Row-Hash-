# SCD Type 2 Incremental Load using Fabric Notebook (with Row Hash)
This project demonstrates how to build a Slowly Changing Dimension Type 2 (SCD2) pipeline using PySpark Notebooks inside Microsoft Fabric Lakehouse.

The goal is to show how to track historical changes in dimension data efficiently while maintaining the full audit trail of updates and new records.

🧭 Project Overview

Source: CSV file stored in the Lakehouse “Files” section

Target: Delta table in the Lakehouse “Tables” section

Processing Engine: PySpark Notebook

Change Detection: Hash-based comparison (row_hash using SHA2_256)

SCD Logic:

Inserts new records

Updates changed records (old versions flagged as inactive)

Preserves full change history

⚙️ Pipeline Steps

Load Source File – Read customer data from Lakehouse Files.

Generate Row Hash – Create a SHA2 hash across key business columns (Name, City, State) to detect changes.

Initialize Target Table – Create a Delta table with SCD2 metadata (IsCurrent, StartDate, EndDate).

Detect New/Changed Records – Compare source and target using row_hash.

Perform SCD Type 2 Merge Logic –

Mark old records as inactive (IsCurrent = False)

Insert new versions (IsCurrent = True)

Validate Results – Display the final Delta table showing both active and historical versions.

🧩 Schema Example
Column	Description
CustomerID	Natural key
Name	Customer name
City	Customer city
State	Customer state
IsCurrent	Flag for active record
StartDate	Record effective timestamp
EndDate	Record expiry timestamp
row_hash	SHA2_256 hash for change detection
🧠 Key Learnings

Implement SCD Type 2 logic using Delta Lake merge operations.

Use row-level hashing for efficient change tracking.

Manage incremental updates directly within Microsoft Fabric Notebooks.

Automate notebook runs via Fabric Data Pipelines for scheduled updates.

📦 Files Included
File	Description
Dim_Customer_Source.csv	Sample source data (Day 1)
Dim_Customer_Source_Day2.csv	Updated source data (Day 2)
SCD2_Fabric_Notebook.py	Full PySpark notebook for the SCD2 pipeline
🚀 Future Enhancements

Integrate with Fabric Data Pipelines for orchestration

Add logging & audit tables for change tracking

Include SCD Type 1 and Type 3 examples for comparison

💬 About This Demo

This is part of a 24-day Microsoft Fabric tutorial series, showcasing real-world data engineering patterns using PySpark, Lakehouse, and Delta tables.

🧡 Data is dummy and generated for learning purposes only.
