### Sample Data
Let's assume we have the following JSON-like data representing financial transactions:

```python
transactions = [
    {"transaction_id": "101", "user": "Alice", "amount": "1000.50", "currency": "USD", "timestamp": "2024-01-01 10:00:00"},
    {"transaction_id": "102", "user": "Bob", "amount": "1500.00", "currency": "USD", "timestamp": "2024-01-01 11:00:00"},
    {"transaction_id": "103", "user": "Charlie", "amount": "1200.25", "currency": "EUR", "timestamp": "2024-01-01 12:00:00"},
    {"transaction_id": "104", "user": "Alice", "amount": "3000.75", "currency": "USD", "timestamp": "2024-01-02 09:30:00"},
]
```

### 1. **Typecasting Columns using `ApplyMapping`**

We want to cast the `transaction_id` to an integer and the `amount` to a `float`.

#### Code:
```python
mapped_dynamic_frame = ApplyMapping.apply(
    frame=dynamic_frame,
    mappings=[
        ("transaction_id", "string", "transaction_id", "int"),
        ("user", "string", "user", "string"),
        ("amount", "string", "amount", "double"),
        ("currency", "string", "currency", "string"),
        ("timestamp", "string", "timestamp", "string")
    ]
)

mapped_df = mapped_dynamic_frame.toDF()
mapped_df.show()
```

#### Output:
```
+--------------+-------+-------+--------+-------------------+
|transaction_id|   user| amount|currency|          timestamp|
+--------------+-------+-------+--------+-------------------+
|           101|  Alice|1000.50|     USD|2024-01-01 10:00:00|
|           102|    Bob|1500.00|     USD|2024-01-01 11:00:00|
|           103|Charlie|1200.25|     EUR|2024-01-01 12:00:00|
|           104|  Alice|3000.75|     USD|2024-01-02 09:30:00|
+--------------+-------+-------+--------+-------------------+
```

### 2. **Filter Records using `Filter`**

We want to filter out all transactions where the `amount` is greater than 1500.

#### Code:
```python
filtered_dynamic_frame = Filter.apply(frame=dynamic_frame, f=lambda x: float(x["amount"]) > 1500)
filtered_df = filtered_dynamic_frame.toDF()
filtered_df.show()
```

#### Output:
```
+--------------+-----+-------+--------+-------------------+
|transaction_id| user| amount|currency|          timestamp|
+--------------+-----+-------+--------+-------------------+
|           104|Alice|3000.75|     USD|2024-01-02 09:30:00|
+--------------+-----+-------+--------+-------------------+
```

### 3. **Drop Fields using `DropFields`**

We want to drop the `currency` field.

#### Code:
```python
dropped_dynamic_frame = dynamic_frame.drop_fields(['currency'])
dropped_df = dropped_dynamic_frame.toDF()
dropped_df.show()
```

#### Output:
```
+--------------+-------+-------+-------------------+
|transaction_id|   user| amount|          timestamp|
+--------------+-------+-------+-------------------+
|           101|  Alice|1000.50|2024-01-01 10:00:00|
|           102|    Bob|1500.00|2024-01-01 11:00:00|
|           103|Charlie|1200.25|2024-01-01 12:00:00|
|           104|  Alice|3000.75|2024-01-02 09:30:00|
+--------------+-------+-------+-------------------+
```

### 4. **Relationalize (Flatten Nested Structures) using `Relationalize`**

Suppose we have nested data such as this:

```python
transactions_nested = [
    {"transaction_id": "101", "user": "Alice", "details": {"amount": "1000.50", "currency": "USD"}, "timestamp": "2024-01-01 10:00:00"},
    {"transaction_id": "102", "user": "Bob", "details": {"amount": "1500.00", "currency": "USD"}, "timestamp": "2024-01-01 11:00:00"},
]
```

#### Code:
```python
relationalized_dynamic_frame = Relationalize.apply(frame=dynamic_frame, staging_path="s3://path-to-temp-storage")

# You can now select tables and flatten
for frame_name in relationalized_dynamic_frame.keys():
    print(frame_name)
    relationalized_dynamic_frame.select(frame_name).toDF().show()
```

#### Output:
This will create separate tables for nested data:
```
Root table:
+--------------+-------+-------------------+
|transaction_id|   user|          timestamp|
+--------------+-------+-------------------+
|           101|  Alice|2024-01-01 10:00:00|
|           102|    Bob|2024-01-01 11:00:00|
+--------------+-------+-------------------+

Details table:
+--------------+-------+--------+
|transaction_id| amount|currency|
+--------------+-------+--------+
|           101|1000.50|     USD|
|           102|1500.00|     USD|
+--------------+-------+--------+
```

### 5. **Join Two DynamicFrames using `Join`**

We have two tables: one for transactions and another for user details. We want to join them based on the `user` field.

#### Code:
```python
transactions = [
    {"transaction_id": "101", "user": "Alice", "amount": "1000.50", "currency": "USD"},
    {"transaction_id": "102", "user": "Bob", "amount": "1500.00", "currency": "USD"}
]

user_details = [
    {"user": "Alice", "location": "USA"},
    {"user": "Bob", "location": "Canada"}
]

# Create two DynamicFrames
transactions_df = DynamicFrame.fromDF(glueContext.spark_session.createDataFrame(transactions), glueContext, "transactions")
user_details_df = DynamicFrame.fromDF(glueContext.spark_session.createDataFrame(user_details), glueContext, "user_details")

# Join DynamicFrames
joined_dynamic_frame = Join.apply(transactions_df, user_details_df, "user", "user")

joined_df = joined_dynamic_frame.toDF()
joined_df.show()
```

#### Output:
```
+--------------+-----+-------+--------+--------+
|transaction_id| user| amount|currency|location|
+--------------+-----+-------+--------+--------+
|           101|Alice|1000.50|     USD|     USA|
|           102|  Bob|1500.00|     USD|  Canada|
+--------------+-----+-------+--------+--------+
```

### 6. **Map Fields using `Map`**

We want to apply a function that adds a tax of 10% to each `amount`.

#### Code:
```python
mapped_dynamic_frame = Map.apply(
    frame=dynamic_frame,
    f=lambda x: {"transaction_id": x["transaction_id"], 
                 "user": x["user"], 
                 "amount_with_tax": float(x["amount"]) * 1.10,
                 "currency": x["currency"]}
)

mapped_df = mapped_dynamic_frame.toDF()
mapped_df.show()
```

#### Output:
```
+--------------+-----+--------------+--------+
|transaction_id| user|amount_with_tax|currency|
+--------------+-----+--------------+--------+
|           101|Alice|        1100.55|     USD|
|           102|  Bob|        1650.00|     USD|
|           103|Charlie|      1320.28|     EUR|
|           104|Alice|        3300.83|     USD|
+--------------+-----+--------------+--------+
```

### 7. **Resolve Choice using `ResolveChoice`**

Suppose there are inconsistent data types in the `amount` field (some are strings, and some are floats). We want to resolve this by casting everything to `double`.

#### Code:
```python
resolved_dynamic_frame = dynamic_frame.resolveChoice(
    specs=[("amount", "cast:double")]
)

resolved_df = resolved_dynamic_frame.toDF()
resolved_df.show()
```

#### Output:
```
+--------------+-------+-------+--------+-------------------+
|transaction_id|   user| amount|currency|          timestamp|
+--------------+-------+-------+--------+-------------------+
|           101|  Alice|1000.50|     USD|2024-01-01 10:00:00|
|           102|    Bob|1500.00|     USD|2024-01-01 11:00:00|
|           103|Charlie|1200.25|     EUR|2024

-01-01 12:00:00|
|           104|  Alice|3000.75|     USD|2024-01-02 09:30:00|
+--------------+-------+-------+--------+-------------------+
```

These examples cover various AWS Glue functionalities that you can apply to financial data, helping you process it for further analysis or ETL tasks.