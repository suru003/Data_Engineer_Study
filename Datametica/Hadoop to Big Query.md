Here's a Python script that automates the process of creating tables in GCP based on schema information extracted from a Hive source database. This script includes mappings for datatypes and constraints, as well as steps to extract and store the resulting SQL `CREATE TABLE` queries.

### Python Script for Automated Table Creation

```python
import pyhive.hive  # for Hive connection
from google.cloud import bigquery  # for BigQuery connection
from google.cloud import storage   # for storing the queries
import json

# Setup Hive connection
def get_hive_connection():
    return pyhive.hive.Connection(host='your_hive_host', port=10000, username='your_username')

# Setup BigQuery client
def get_bigquery_client():
    return bigquery.Client(project='your_project_id')

# Setup GCS client
def get_gcs_client():
    return storage.Client(project='your_project_id')

# Dictionary to map Hive data types to BigQuery
data_type_mapping = {
    'string': 'STRING',
    'int': 'INT64',
    'bigint': 'INT64',
    'double': 'FLOAT64',
    'float': 'FLOAT64',
    'boolean': 'BOOL',
    'timestamp': 'TIMESTAMP',
    'date': 'DATE'
}

# Sample dictionary for mapping other constraints
constraint_mapping = {
    'PRIMARY_KEY': 'PRIMARY KEY',
    'PARTITION_BY': 'PARTITION BY'
}

# Fetch schema from Hive source
def fetch_hive_schema(hive_connection, table_name):
    cursor = hive_connection.cursor()
    cursor.execute(f"DESCRIBE {table_name}")
    schema_info = cursor.fetchall()
    return schema_info

# Convert Hive schema to BigQuery schema and generate CREATE TABLE statements
def create_bigquery_table_statement(schema_info, table_name):
    fields = []
    for column, data_type, _ in schema_info:
        mapped_type = data_type_mapping.get(data_type, 'STRING')  # Default to STRING if not in mapping
        fields.append(f"`{column}` {mapped_type}")

    fields_str = ',\n  '.join(fields)
    create_table_query = f"CREATE TABLE `{table_name}` (\n  {fields_str}\n);"
    return create_table_query

# Store the generated SQL in GCS
def store_query_in_gcs(gcs_client, bucket_name, table_name, query):
    bucket = gcs_client.get_bucket(bucket_name)
    blob = bucket.blob(f'sql_queries/{table_name}_create_table.sql')
    blob.upload_from_string(query)
    print(f"Stored create table query for {table_name} in GCS.")

# Main function to migrate tables
def migrate_table(hive_connection, bigquery_client, gcs_client, table_name, bucket_name):
    # Fetch schema from Hive
    schema_info = fetch_hive_schema(hive_connection, table_name)

    # Generate CREATE TABLE statement for BigQuery
    create_table_query = create_bigquery_table_statement(schema_info, table_name)
    
    # Execute the CREATE TABLE in BigQuery
    try:
        bigquery_client.query(create_table_query).result()
        print(f"Table {table_name} created successfully in BigQuery.")
    except Exception as e:
        print(f"Error creating table {table_name} in BigQuery: {e}")
    
    # Store the query in GCS for record-keeping and backup
    store_query_in_gcs(gcs_client, bucket_name, table_name, create_table_query)

# Example usage
def main():
    hive_connection = get_hive_connection()
    bigquery_client = get_bigquery_client()
    gcs_client = get_gcs_client()

    # List of tables to migrate
    tables_to_migrate = ['table1', 'table2', 'table3']
    bucket_name = 'your_gcs_bucket_name'

    for table_name in tables_to_migrate:
        migrate_table(hive_connection, bigquery_client, gcs_client, table_name, bucket_name)

    # Close Hive connection after migration
    hive_connection.close()

if __name__ == "__main__":
    main()
```

### Key Elements of the Script

1. **Data Type Mapping**:
   - The `data_type_mapping` dictionary translates Hive data types to BigQuery data types.
   
2. **Constraint Mapping**:
   - This is a placeholder to map additional constraints (e.g., `PRIMARY_KEY`), which can be expanded based on specific needs.

3. **Fetching Hive Schema**:
   - The `fetch_hive_schema()` function queries Hive to get schema information for each table.

4. **Generating SQL Statements**:
   - The `create_bigquery_table_statement()` function generates the `CREATE TABLE` SQL statement using BigQuery syntax based on the mapped schema.

5. **Storage in Google Cloud Storage (GCS)**:
   - The `store_query_in_gcs()` function saves the generated SQL statements to GCS as a backup.

6. **Executing the Migration**:
   - The `migrate_table()` function orchestrates the schema extraction, table creation, and query storage in GCS.

### Prerequisites

- Ensure the required libraries are installed:
    ```bash
    pip install pyhive google-cloud-bigquery google-cloud-storage
    ```
- Configure your Google Cloud and Hive credentials as needed for authentication and connectivity.

### Improvements to Consider
- **Schema Validation**: Add validation checks to ensure consistency between Hive and BigQuery schemas.
- **Error Handling**: Implement detailed error logging to capture any discrepancies or execution issues.
- **Logging**: Incorporate logging to provide clear status updates at each stage of the migration. 

This script ensures that tables are accurately created in GCP based on the source schema while reducing manual work and the potential for human error.