### Technical Details of Schema Validation Using AWS Glue

#### Problem:
In this project, the goal was to migrate data from an on-premise system to **AWS Redshift** using **AWS Glue** as the ETL framework. However, during the migration, we encountered several issues related to data schema mismatches, where certain fields were not mapped correctly from the source schema to the target Redshift schema. This led to rows failing to load into Redshift and disrupted the migration process.

One specific issue was with a nested field (address) that was represented as a **JSON object** in the source, but the transformation logic tried to map it as a single string field in Redshift. This schema mismatch was not flagged during the initial transformation due to an assumption of backward compatibility. AWS Glue Crawlers detected this issue, but because no explicit validation was in place, the alert was missed.

To address this, I wrote a custom Python script for AWS Glue to automate schema validation before proceeding with data migration. This ensured that data types, formats, and null value handling were consistent, preventing similar issues from recurring.

---

### Discovery Process:
1. **AWS Glue Crawlers** detected the schema and generated a Data Catalog, identifying mismatches between the source data and Redshift target tables.
2. In the **AWS Glue** logs, I identified that rows containing the nested **address** field failed to load into Redshift. Upon investigating the logs, I found that the **address** field, structured as a JSON object in the source data, was being incorrectly mapped to a single string in Redshift.
   
   **Example of Incorrect Mapping**:
   ```json
   {
     "address": {
       "street": "123 Main St",
       "city": "New York",
       "state": "NY",
       "zipcode": "10001"
     }
   }
   ```
   In the migration, this entire nested address was being converted into:
   ```text
   "123 Main St, New York, NY, 10001"
   ```

   This approach failed because the target Redshift table expected individual columns for `street`, `city`, `state`, and `zipcode`.

---

### Solution: Custom Python Script for Schema Validation

I wrote a custom Python script within **AWS Glue** to validate the schema before migration. This script ensured that each field in the source data matched the expected schema in Redshift.

Here are the key components of the script:

1. **Fetching Schema Information:**
   First, the script fetched the schema information for both the source data (stored in S3) and the target table in Redshift by leveraging the **AWS Glue Data Catalog**.

   **Example Code:**
   ```python
   import boto3
   
   glue = boto3.client('glue')
   
   def get_schema(table_name):
       response = glue.get_table(DatabaseName='source_db', Name=table_name)
       return response['Table']['StorageDescriptor']['Columns']

   source_schema = get_schema('source_table')
   target_schema = get_schema('redshift_table')
   ```

2. **Schema Comparison Logic:**
   The next step was to compare the source schema with the target schema. I created a logic that checks for:
   - **Field existence**: Every field in the source should exist in the target.
   - **Data type match**: Ensures that the data types (e.g., `string`, `int`, `float`, `array`) align.
   - **Nested field handling**: Special handling for nested fields like the address field.

   **Example Code for Type Checking:**
   ```python
   def check_schema_compatibility(source_schema, target_schema):
       mismatches = []
       for source_field in source_schema:
           found = False
           for target_field in target_schema:
               if source_field['Name'] == target_field['Name']:
                   if source_field['Type'] != target_field['Type']:
                       mismatches.append((source_field['Name'], source_field['Type'], target_field['Type']))
                   found = True
                   break
           if not found:
               mismatches.append((source_field['Name'], 'Not found in target'))
       return mismatches
   
   mismatches = check_schema_compatibility(source_schema, target_schema)
   ```

3. **Handling Nested Fields:**
   For nested fields, such as the **address** field, I implemented logic to recursively check the subfields in the JSON structure and ensure they were correctly mapped to the corresponding target columns in Redshift.

   **Example of Nested Field Validation:**
   ```python
   def handle_nested_fields(field):
       if field['Type'] == 'struct':
           for subfield in field['Children']:
               check_field(subfield)
   
   for field in source_schema:
       if field['Type'] == 'struct':
           handle_nested_fields(field)
   ```

   This ensured that fields such as `street`, `city`, `state`, and `zipcode` were properly mapped to individual Redshift columns, instead of being grouped into a single string.

4. **Error Logging and Alerting:**
   If any mismatches were detected, the script generated detailed logs using **AWS CloudWatch** and raised alerts via **SNS (Simple Notification Service)**, ensuring that the team would be notified immediately of any schema mismatches during future migrations.

   **Example Code for Logging and Alerts:**
   ```python
   import logging
   import boto3
   
   logging.basicConfig(level=logging.INFO)
   sns = boto3.client('sns')
   
   def log_and_alert(mismatches):
       for mismatch in mismatches:
           logging.error(f"Schema mismatch found: {mismatch}")
       
       if mismatches:
           sns.publish(
               TopicArn='arn:aws:sns:us-east-1:123456789012:MigrationAlerts',
               Message=f'Schema mismatches detected: {mismatches}',
               Subject='ETL Migration Error'
           )
   
   log_and_alert(mismatches)
   ```

5. **Handling Missing or Null Values:**
   I added additional logic to handle missing or null values in the source data. For example, if a field was nullable in the source but not nullable in Redshift, I added a transformation step to replace null values with default values before migration.

   **Example Transformation for Null Handling:**
   ```python
   def handle_null_values(row):
       if row['address']['street'] is None:
           row['address']['street'] = 'Unknown Street'
       return row
   ```

---

### Outcome:
By implementing this custom Python Glue script, I was able to:
- **Automate schema validation** before any data migration steps, ensuring data consistency between the source and target.
- Correctly map nested fields like `address` into the appropriate target columns in Redshift.
- **Log and alert the team** in case of any schema mismatches or errors during future migrations.
- Ensure that **null values** were handled appropriately to prevent future load failures.

This script not only resolved the immediate issues we faced during the migration, but also became a reusable tool that could be applied to future data migration projects, aligning with the **Invent and Simplify** principle.