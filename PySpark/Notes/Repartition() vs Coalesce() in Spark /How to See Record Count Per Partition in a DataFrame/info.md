In Apache Spark, you can see the **record count per partition** in a DataFrame using PySpark by inspecting the underlying RDD. This allows you to check the distribution of records across partitions, which is crucial for understanding performance bottlenecks and optimizing partition sizes.

### 1. **Getting Record Count per Partition**
To see the record count per partition in a PySpark DataFrame, you can use the following steps:

#### Example:
```python
# Sample DataFrame
data = [("Alice", 34), ("Bob", 45), ("Catherine", 29), ("David", 23), ("Eve", 31)]
columns = ["Name", "Age"]
df = spark.createDataFrame(data, schema=columns)

# Convert DataFrame to RDD and map partitions to their record count
partition_counts = df.rdd.mapPartitions(lambda partition: [len(list(partition))]).collect()

# Print the record count per partition
for i, count in enumerate(partition_counts):
    print(f"Partition {i}: {count} records")
```

### **Explanation:**
1. **`df.rdd`**: Converts the DataFrame to its underlying RDD.
2. **`mapPartitions()`**: Applies the function to each partition. The function iterates through each partition, converts it into a list, and returns the length of the list (i.e., the number of records).
3. **`collect()`**: Collects the result back to the driver.

#### **Output Example:**
```
Partition 0: 3 records
Partition 1: 2 records
```

### 2. **Limitations**
- **Memory Overhead**: If the partitions are too large, converting them to a list using `mapPartitions()` can cause memory issues. For extremely large partitions, this method is inefficient.
- **Shuffling**: If you repartition your data, Spark will shuffle the data. Shuffling is an expensive operation, so it should be minimized unless necessary for even distribution or performance optimization.

### 3. **When to Use**
- **Performance Tuning**: Understanding partition sizes helps you tune Spark jobs. Uneven partitions may lead to skewed workloads, where some executors handle more data than others, leading to inefficient processing.
- **Data Skew**: If one partition has significantly more records than others, it can cause a "straggler," where a single task takes much longer to complete.
- **Repartitioning Decisions**: Checking partition sizes can help you decide whether to increase or decrease the number of partitions using `repartition()` or `coalesce()` for better parallelism.

### 4. **Repartition and Coalesce**
- **`repartition(n)`**: Increases or decreases the number of partitions by shuffling data across the network. Use it to increase parallelism.
  
    ```python
    df_repartitioned = df.repartition(4)
    ```

    - **When to use**: When you want to redistribute the data evenly across a specified number of partitions.
    - **Limitation**: Causes a shuffle, which is computationally expensive.
  
- **`coalesce(n)`**: Reduces the number of partitions by merging existing partitions without a full shuffle. This is more efficient than repartitioning but can only decrease the number of partitions.

    ```python
    df_coalesced = df.coalesce(2)
    ```

    - **When to use**: When you want to reduce the number of partitions without causing a shuffle.
    - **Limitation**: Coalesce doesn't guarantee an even distribution of data across the resulting partitions.

### 5. **Understanding Partition Sizes with Sample Outputs**
Let’s look at examples of different partition sizes and how they affect data distribution.

#### **Example 1: Small Dataset**
```python
data = [(1,), (2,), (3,), (4,), (5,)]
df = spark.createDataFrame(data, ["Number"])

# Repartition to 3 partitions
df_repartitioned = df.repartition(3)
partition_counts = df_repartitioned.rdd.mapPartitions(lambda partition: [len(list(partition))]).collect()

for i, count in enumerate(partition_counts):
    print(f"Partition {i}: {count} records")
```

#### **Output:**
```
Partition 0: 2 records
Partition 1: 1 record
Partition 2: 2 records
```

Here, data is distributed somewhat evenly across the 3 partitions.

#### **Example 2: Skewed Dataset**
```python
data = [("A",) for _ in range(100)] + [("B",) for _ in range(5)]
df = spark.createDataFrame(data, ["Letter"])

# Coalesce to 2 partitions
df_coalesced = df.coalesce(2)
partition_counts = df_coalesced.rdd.mapPartitions(lambda partition: [len(list(partition))]).collect()

for i, count in enumerate(partition_counts):
    print(f"Partition {i}: {count} records")
```

#### **Output:**
```
Partition 0: 100 records
Partition 1: 5 records
```

Even though we reduced the number of partitions, there is a data skew where one partition has much more data than the other.

### 6. **Other PySpark Partitioning Functions**
Here are a few common partitioning-related functions:

- **`getNumPartitions()`**: Returns the number of partitions in an RDD or DataFrame.
  
    ```python
    num_partitions = df.rdd.getNumPartitions()
    print(f"Number of partitions: {num_partitions}")
    ```

- **`partitionBy()`**: For key-value RDDs, allows you to partition data by keys using a custom partitioning function.
  
    ```python
    rdd = df.rdd.map(lambda row: (row.Name, row.Age))
    partitioned_rdd = rdd.partitionBy(3)  # Partitions the RDD into 3 partitions based on keys
    ```

- **`glom()`**: Aggregates elements within each partition into a list, allowing you to see the partition contents without a shuffle.

    ```python
    partitions_content = df.rdd.glom().collect()
    for i, partition in enumerate(partitions_content):
        print(f"Partition {i}: {partition}")
    ```

### 7. **Common Parameters to Functions**
- **`repartition(n)`**: Redistributes data into `n` partitions (with shuffle).
  
    - Parameters:
        - `n`: Number of partitions to redistribute data into.
  
- **`coalesce(n)`**: Reduces the number of partitions (without shuffle).
  
    - Parameters:
        - `n`: Number of partitions to reduce data into.

### Conclusion
In PySpark, inspecting the record count per partition is essential for optimizing performance and avoiding data skew. While `repartition()` allows you to control the number of partitions for better parallelism, `coalesce()` is useful when reducing partitions without a full shuffle. Understanding these operations and their trade-offs is crucial for tuning Spark applications for efficiency.