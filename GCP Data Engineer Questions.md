Real Time GCP Data Engineer Interview Questions
1.     Can you explain the key components of a data pipeline on GCP and their roles in data processing?
2.     How does BigQuery handle structured and semi-structured data? What are nested and repeated fields, and how would you query them?
3.     What is the difference between Dataflow and Dataproc, and when would you choose one over the other?
4.     Explain the use of Pub/Sub in a real-time data processing pipeline. How do you ensure message delivery and processing reliability?
5.     How does GCP Cloud Composer work, and how does it compare with other workflow orchestration tools like Apache Airflow?
6.     Can you explain the concept of Authorized Views in BigQuery and how they enhance data security?
7.     You are tasked with ingesting JSON files from Cloud Storage, transforming the data using a Dataflow pipeline, and storing it in BigQuery. How would you design this pipeline?
8.     If a scheduled Airflow DAG fails in the middle of execution, how would you troubleshoot and ensure a successful rerun?
9.     A downstream analytics team is reporting inconsistent data in their dashboards. The data is sourced from a BigQuery dataset you manage. How would you investigate and resolve this?
10.     Your team is seeing significant delays in Dataflow jobs due to increasing data volume. How would you diagnose and optimize performance?
11.     You are working on a data pipeline project, and your team is following GitFlow. You are tasked with implementing a new feature for transforming data using a new Dataflow job.
12.     What are the steps to set up a basic GitHub Actions workflow for testing your Python scripts. What files would you need to create, and what steps would you include to install dependencies, run tests, and report results?
13.     After successful testing, you need to automate the deployment of your data pipeline code to GCP using GitHub Actions. The deployment includes:
Ø Uploading the updated script to Cloud Storage  
Ø Deploying a new Dataflow job

14.     Write a Python script to:

Ø Read a JSON file from GCS.  
Ø Transform the data to calculate the total sales revenue for each product.  
Ø Write the transformed data back to a new JSON file in GCS.

15.     Write a basic GitHub Actions YAML configuration file that automates the deployment process.
Include necessary steps like authenticating with GCP, uploading files to GCS, and triggering a Dataflow job.