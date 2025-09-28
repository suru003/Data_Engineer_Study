Certainly! The `col` and `when` functions from `pyspark.sql.functions` are powerful tools used to manipulate DataFrame columns based on conditional logic. Here's an example that demonstrates their usage.

### Example Scenario
Let’s say you have a DataFrame containing employee information, including their salary. You want to create a new column, `salary_category`, that categorizes employees into "High", "Medium", and "Low" based on their salary.

### Sample Code

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, when

# Initialize a Spark session
spark = SparkSession.builder \
    .appName("Col and When Example") \
    .getOrCreate()

# Sample data
data = [
    (1, "Alice", 70000),
    (2, "Bob", 50000),
    (3, "Catherine", 30000),
    (4, "David", 80000),
    (5, "Eva", 150000)
]

# Create a DataFrame
df = spark.createDataFrame(data, ["id", "name", "salary"])

# Display the original DataFrame
print("Original DataFrame:")
df.show()

# Categorize salaries into 'High', 'Medium', 'Low'
df_with_category = df.withColumn(
    "salary_category",
    when(col("salary") > 70000, "High")
    .when((col("salary") <= 70000) & (col("salary") >= 40000), "Medium")
    .otherwise("Low")
)

# Display the updated DataFrame with salary categories
print("Updated DataFrame with Salary Categories:")
df_with_category.show()
```

### Explanation
1. **Creating the Spark Session**: Initializes the Spark session.
2. **Sample Data**: Creates a list of tuples representing employee IDs, names, and salaries.
3. **Creating the DataFrame**: Converts the sample data into a Spark DataFrame with the specified column names.
4. **Displaying the Original DataFrame**: Shows the contents of the original DataFrame.
5. **Using `when` and `col`**:
   - The `when` function is used to implement conditional logic.
   - `col("salary") > 70000` checks if the salary is greater than 70,000, categorizing it as "High".
   - The second `when` checks if the salary is between 40,000 and 70,000, categorizing it as "Medium".
   - The `otherwise` function assigns "Low" for any other values (i.e., salaries below 40,000).
6. **Creating a New Column**: The `withColumn` method creates a new column `salary_category` based on the conditions defined.
7. **Displaying the Updated DataFrame**: Shows the DataFrame with the newly added salary categories.

### Expected Output
When you run the above code, you should see output similar to this:

#### Original DataFrame:
```
+---+---------+------+
| id|     name|salary|
+---+---------+------+
|  1|    Alice| 70000|
|  2|      Bob| 50000|
|  3|Catherine| 30000|
|  4|    David| 80000|
|  5|      Eva|150000|
+---+---------+------+
```

#### Updated DataFrame with Salary Categories:
```
+---+---------+------+-------------+
| id|     name|salary|salary_category|
+---+---------+------+-------------+
|  1|    Alice| 70000|        Medium|
|  2|      Bob| 50000|        Medium|
|  3|Catherine| 30000|           Low|
|  4|    David| 80000|         High|
|  5|      Eva|150000|         High|
+---+---------+------+-------------+
```

### Summary
- **`col`**: Allows you to reference a column in a DataFrame by name.
- **`when`**: Implements conditional logic to create new columns based on existing data.
- The combined usage of these functions enables flexible data transformations in PySpark.