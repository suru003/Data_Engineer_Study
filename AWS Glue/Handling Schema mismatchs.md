After identifying the mismatches using the `check_schema_compatibility` function, the process of handling them can be broken down into a few key steps. Here’s how the mismatches were typically handled:

### 1. **Logging the Mismatches**
   Once mismatches were detected, they were logged for debugging purposes using a logging framework like **AWS CloudWatch** or **Python’s logging module**. This would help keep track of schema issues and give insights for future migrations.

   **Example:**
   ```python
   import logging
   
   logging.basicConfig(level=logging.INFO)
   
   mismatches = check_schema_compatibility(source_schema, target_schema)
   
   if mismatches:
       for mismatch in mismatches:
           logging.error(f"Schema mismatch: {mismatch[0]} expected {mismatch[2]} but found {mismatch[1]}")
   else:
       logging.info("No schema mismatches found.")
   ```

### 2. **Automatic Resolution or Transformation Logic**
   For certain types of mismatches, automated transformations were applied to resolve them. For instance:
   
   - **Data type mismatches**: For minor mismatches (e.g., `string` vs `varchar`), I used transformation logic to convert the source data type into the correct target type.
   - **Nullable fields**: If the source schema allowed null values but the target did not, the transformation logic replaced null values with a default value.
   
   **Example Code for Resolving Type Mismatches:**
   ```python
   def resolve_type_mismatch(source_field, target_field):
       # Example: Convert string to varchar for Redshift
       """
        Handles common data type mismatches and returns True if conversion is successful.
        """
        # Example: Convert string to varchar for Redshift
        if source_field['Type'] == 'string' and target_field['Type'] == 'varchar':
            return True
        
        # Example: Convert integer to bigint
        if source_field['Type'] == 'int' and target_field['Type'] == 'bigint':
            return True
        
        # Example: Convert float to double precision
        if source_field['Type'] == 'float' and target_field['Type'] == 'double':
            return True
    
        # Example: Convert boolean to tinyint (Redshift stores booleans as tinyints)
        if source_field['Type'] == 'boolean' and target_field['Type'] == 'tinyint':
            return True
        
        # Example: Handle nullables (null in source, but not in target)
        if source_field['Type'] == 'null' and target_field['Type'] != 'null':
            # Implement transformation logic to replace nulls with defaults
            return True
    
        # If no conversion rule applies, return False
        return False

   for mismatch in mismatches:
       source_field, source_type, target_type = mismatch
       if resolve_type_mismatch(source_field, target_type):
           logging.info(f"Resolved type mismatch for {source_field}")
       else:
           logging.error(f"Cannot resolve mismatch for {source_field}")
   ```

**Additional Transformations (Custom Logic):**
   For other transformations such as handling nested structures (e.g., JSON in the source mapped to multiple fields in Redshift), custom transformation logic would be added in the ETL pipeline. 

   **Example for Nested Structure Handling:**
   ```python
   def handle_nested_fields(field, target_schema):
       if field['Type'] == 'struct':
           for subfield in field['Children']:
               check_field(subfield, target_schema)
   
   for field in source_schema:
       if field['Type'] == 'struct':
           handle_nested_fields(field, target_schema)
   ```

### 3. **Manual Intervention**
   If the mismatches were critical (e.g., structural mismatches or fields not present in the target schema), an alert was raised for manual intervention. This involved updating the Redshift schema, adjusting the ETL logic, or performing custom transformations.

   - **Alerting via SNS**: If mismatches could not be automatically resolved, an alert was triggered using **AWS SNS** to notify relevant stakeholders about the need for manual intervention.

   **Example:**
   ```python
   import boto3
   
   sns = boto3.client('sns')
   
   if mismatches:
       # Send SNS notification if unresolved mismatches exist
       sns.publish(
           TopicArn='arn:aws:sns:us-east-1:123456789012:SchemaMismatchAlerts',
           Message=f"Schema mismatches detected: {mismatches}",
           Subject="Schema Validation Failure"
       )
   ```

### 4. **Schema Adjustment**
   If the source schema was found to be correct and the target schema was outdated, the Redshift schema was updated to match the source structure. This involved altering the Redshift table to accommodate new fields or adjust field types.

   **Example (Using Redshift `ALTER` statement):**
   ```sql
   ALTER TABLE my_table ADD COLUMN new_field VARCHAR(255);
   ```

### 5. **Testing and Validation**
   After handling mismatches, the data migration process was re-run to ensure that the schema issues were resolved. Additional test cases were implemented to validate the changes, ensuring the integrity of the migrated data.

   **Example of Re-running Schema Validation Post-Changes:**
   ```python
   mismatches_after_fix = check_schema_compatibility(source_schema, target_schema)
   
   if not mismatches_after_fix:
       logging.info("Schema validation successful after fixes.")
   else:
       logging.error(f"Remaining mismatches: {mismatches_after_fix}")
   ```

### 6. **Documentation and Future Prevention**
   Lastly, documentation was updated to include the schema mismatches and how they were resolved. New rules were added to prevent similar issues in future migrations. For example, adding automated validation steps during each migration job.

   **Preventative Measures Example:**
   - **Automated tests**: Unit tests for schema validation were added to check compatibility before the ETL jobs were triggered.
   - **Schema enforcement policies**: Policies were enforced to flag any schema changes in the source data automatically.

By combining these strategies, the schema mismatches were effectively handled, ensuring smooth data migration and reducing future risks.

```python

```
When a source schema is deemed correct but the target schema (in Redshift) is outdated, you can adjust the Redshift schema to match the source schema by using **SQL `ALTER` statements**. Here are a few scenarios with relevant SQL queries and Python code examples to execute them programmatically.

### 1. **Adding New Columns**
   If the source schema contains fields that do not exist in the target schema, you'll need to add these new columns to your Redshift table.

   **SQL Example (Adding a New Column):**
   ```sql
   ALTER TABLE customer_table ADD COLUMN address VARCHAR(255);
   ```

   **Python Example (Executing the Query using `psycopg2`):**
   ```python
   import psycopg2

   # Connect to Redshift
   conn = psycopg2.connect(
       dbname='mydatabase',
       user='myuser',
       password='mypassword',
       host='my-redshift-cluster.amazonaws.com',
       port='5439'
   )
   cursor = conn.cursor()

   # SQL Query to add a new column
   add_column_query = "ALTER TABLE customer_table ADD COLUMN address VARCHAR(255);"

   try:
       cursor.execute(add_column_query)
       conn.commit()
       print("Column added successfully.")
   except Exception as e:
       print(f"Error: {e}")
       conn.rollback()
   finally:
       cursor.close()
       conn.close()
   ```

### 2. **Modifying Column Data Types**
   If the data types in the source schema are different from the target, you may need to modify the column types in Redshift to ensure compatibility.

   **SQL Example (Modifying Column Type):**
   ```sql
   ALTER TABLE orders_table ALTER COLUMN order_date TYPE TIMESTAMP;
   ```

   **Python Example:**
   ```python
   modify_column_type_query = "ALTER TABLE orders_table ALTER COLUMN order_date TYPE TIMESTAMP;"

   try:
       cursor.execute(modify_column_type_query)
       conn.commit()
       print("Column type modified successfully.")
   except Exception as e:
       print(f"Error: {e}")
       conn.rollback()
   ```

### 3. **Dropping Unused Columns**
   If there are columns in the target schema that are no longer present in the source schema, you might want to drop those unused columns.

   **SQL Example (Dropping a Column):**
   ```sql
   ALTER TABLE employee_table DROP COLUMN old_email;
   ```

   **Python Example:**
   ```python
   drop_column_query = "ALTER TABLE employee_table DROP COLUMN old_email;"

   try:
       cursor.execute(drop_column_query)
       conn.commit()
       print("Column dropped successfully.")
   except Exception as e:
       print(f"Error: {e}")
       conn.rollback()
   ```

### 4. **Renaming Columns**
   Sometimes, columns might be renamed in the source schema, requiring you to rename them in the target schema to maintain consistency.

   **SQL Example (Renaming a Column):**
   ```sql
   ALTER TABLE product_table RENAME COLUMN prod_desc TO product_description;
   ```

   **Python Example:**
   ```python
   rename_column_query = "ALTER TABLE product_table RENAME COLUMN prod_desc TO product_description;"

   try:
       cursor.execute(rename_column_query)
       conn.commit()
       print("Column renamed successfully.")
   except Exception as e:
       print(f"Error: {e}")
       conn.rollback()
   ```

### 5. **Adding Constraints**
   If the source schema includes new constraints such as `NOT NULL`, `PRIMARY KEY`, or `UNIQUE`, you may want to update the Redshift schema accordingly.

   **SQL Example (Adding a NOT NULL Constraint):**
   ```sql
   ALTER TABLE customer_table ALTER COLUMN email SET NOT NULL;
   ```

   **Python Example:**
   ```python
   add_constraint_query = "ALTER TABLE customer_table ALTER COLUMN email SET NOT NULL;"

   try:
       cursor.execute(add_constraint_query)
       conn.commit()
       print("Constraint added successfully.")
   except Exception as e:
       print(f"Error: {e}")
       conn.rollback()
   ```

### 6. **Example: Schema Adjustment Workflow**
   Here's how a workflow can look for automating schema adjustments based on mismatches:

   ```python
   def adjust_schema(mismatches):
       for mismatch in mismatches:
           source_field, source_type, target_field, target_type = mismatch
           
           if source_type == 'VARCHAR' and target_type == 'STRING':
               alter_query = f"ALTER TABLE {target_field['table_name']} ALTER COLUMN {target_field['Name']} TYPE VARCHAR(255);"
           elif 'NOT FOUND' in target_type:
               alter_query = f"ALTER TABLE {target_field['table_name']} ADD COLUMN {source_field['Name']} {source_field['Type']};"
           else:
               print(f"Manual intervention needed for: {mismatch}")
               continue

           try:
               cursor.execute(alter_query)
               conn.commit()
               print(f"Schema adjusted for {source_field['Name']}")
           except Exception as e:
               print(f"Error: {e}")
               conn.rollback()

   # Example mismatch list
   mismatches = [
       ('address', 'VARCHAR', 'address', 'STRING'),
       ('phone_number', 'VARCHAR', 'Not found in target'),
   ]

   adjust_schema(mismatches)
   ```

### 7. **Validation After Schema Adjustment**
   After making schema changes, it's important to re-run schema validation to ensure the target schema now matches the source schema.

   **Python Example:**
   ```python
   mismatches_after_adjustment = check_schema_compatibility(source_schema, target_schema)

   if not mismatches_after_adjustment:
       logging.info("Schema adjustment successful. No more mismatches.")
   else:
       logging.error(f"Remaining mismatches: {mismatches_after_adjustment}")
   ```

By using SQL `ALTER` statements in combination with Python scripts for automation, you can efficiently manage Redshift schema adjustments to maintain consistency between your source and target schemas.