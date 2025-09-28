Given a dataset containing alphanumeric values and integers, how would you extract specific alphanumeric sequences like "ML," "GM," and "LTR" and create a new DataFrame to view only these sequences in Spark?

---
You can use **PySpark** with the **regexp_extract()** function from the **pyspark.sql.functions** module to extract specific alphanumeric sequences like `"ML"`, `"GM"`, and `"LTR"`, and create a new **DataFrame** containing only these values.  

### **Solution Approach**
1. **Use `regexp_extract()`** to extract the required sequences from a column containing alphanumeric values.  
2. **Filter out null values** where no match was found.  
3. **Create a new DataFrame** with only the extracted sequences.  

---

### **Example Implementation in PySpark**
```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import regexp_extract, col

# Initialize Spark session
spark = SparkSession.builder.appName("ExtractAlphanumeric").getOrCreate()

# Sample Data
data = [
    (1, "Product-ML456"),
    (2, "Category-GM789"),
    (3, "ItemLTR12"),
    (4, "RandomValue"),
    (5, "NewGM456"),
    (6, "LTR-Package"),
    (7, "NoMatchHere")
]

# Create DataFrame
df = spark.createDataFrame(data, ["id", "value"])

# Define regex pattern to extract ML, GM, or LTR
pattern = "(ML|GM|LTR)"

# Extract the alphanumeric sequences using regexp_extract()
df_extracted = df.withColumn("Extracted_Value", regexp_extract(col("value"), pattern, 1))

# Filter out rows where no match was found
df_filtered = df_extracted.filter(col("Extracted_Value") != "")

# Show Results
df_filtered.show()
```

---

### **Expected Output**
```
+---+--------------+---------------+
|id | value        | Extracted_Value |
+---+--------------+---------------+
| 1 | Product-ML456  | ML           |
| 2 | Category-GM789 | GM           |
| 3 | ItemLTR12     | LTR          |
| 5 | NewGM456      | GM           |
| 6 | LTR-Package   | LTR          |
+---+--------------+---------------+
```

---

### **Explanation**
- `regexp_extract(col("value"), pattern, 1)` extracts the first occurrence of **ML, GM, or LTR** from the `value` column.  
- Rows where no match is found (`""`) are filtered out using `df_filtered.filter(col("Extracted_Value") != "")`.  
- The resulting DataFrame contains only rows where the specified sequences are present.  

Would you like me to extend this solution to handle multiple occurrences within the same string? 🚀