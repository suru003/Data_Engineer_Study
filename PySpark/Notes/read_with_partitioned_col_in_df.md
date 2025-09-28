When you manually specify the partition paths in PySpark (e.g., providing paths like `s3a://bucket/path/to/table/year=2023/month=08/day=15/`), **PySpark will not automatically add the partition columns** (such as `year`, `month`, `day`) into the resulting DataFrame. This happens because PySpark infers partition columns by analyzing the directory structure, but when you provide a specific path, it doesn't perform that inference.

However, you can add the partition columns manually in the DataFrame by extracting them from the path if needed.

### Example for Manually Adding Partition Columns

If you are reading specific partitions by providing paths, you can manually create the partition columns after reading the data.

```python
from pyspark.sql import functions as F

# Specify partition paths explicitly
partition_path = "s3a://your-bucket-name/path/to/table/year=2023/month=08/day=15/"

# Read data from specific partition
df = spark.read.parquet(partition_path)

# Manually add partition columns based on the path
df = df.withColumn("year", F.lit(2023)) \
       .withColumn("month", F.lit(8)) \
       .withColumn("day", F.lit(15))

df.show()
```

### Automating the Process with Multiple Partition Paths

If you're reading multiple partition paths, you can add the partition columns by extracting the values from the folder structure programmatically.

```python
from pyspark.sql import functions as F

# List of partition paths
partition_paths = [
    "s3a://your-bucket-name/path/to/table/year=2023/month=08/day=15/",
    "s3a://your-bucket-name/path/to/table/year=2023/month=08/day=16/"
]

# Read data from partition paths
df = spark.read.parquet(*partition_paths)

# Extract partition info from the paths (this step is manual and based on path structure)
# Example assumes path structure is consistent
df = df.withColumn("year", F.regexp_extract(F.input_file_name(), r'year=(\d+)', 1).cast("int")) \
       .withColumn("month", F.regexp_extract(F.input_file_name(), r'month=(\d+)', 1).cast("int")) \
       .withColumn("day", F.regexp_extract(F.input_file_name(), r'day=(\d+)', 1).cast("int"))

df.show()
```

### Explanation:

1. **`input_file_name()`**: This function returns the full file path for each partitioned file being read.
   
2. **`regexp_extract()`**: This extracts the values of the partition columns (e.g., `year`, `month`, `day`) using regular expressions. For example, `r'year=(\d+)'` matches `year=2023` and extracts `2023`.

3. **`withColumn()`**: You use this to create new columns (`year`, `month`, `day`) from the extracted values.

### Partition Column Addition by Default

If you use the root path of a partitioned directory (e.g., `s3a://bucket/path/to/table/`), PySpark will automatically infer the partition columns. So if your partition structure is Hive-style (`year=2023/month=08/day=15`), PySpark will add `year`, `month`, and `day` columns automatically:

```python
# Automatically infer partition columns
df = spark.read.parquet("s3a://your-bucket-name/path/to/table/")
df.show()
```

In this case, `year`, `month`, and `day` columns will appear in the DataFrame without any manual intervention.

### Conclusion:
- **When specifying partition paths directly**, PySpark does not automatically add partition columns.
- You can **manually add partition columns** by using `withColumn()` and `lit()` functions, or programmatically extract them from the file path using `regexp_extract()`.
### - **If you point to the root directory** of the partitioned dataset, PySpark will automatically infer the partition columns.