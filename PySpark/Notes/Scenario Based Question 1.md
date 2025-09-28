Data Engineering Questions!  
**Scenario Based**

### Debugging a Slow PySpark Job

    Interviewer: A PySpark job is taking longer than expected to complete. How would you debug and optimize it?

Candidate:

    1. Analyze the DAG in the Spark UI to identify stages causing delays.
    2. Check for skewed partitions by using df.rdd.glom().map(len).collect().
    3. Use caching or checkpointing to optimize frequently accessed intermediate data.
    4. Reduce unnecessary actions and persist only reusable transformations.


Code Example:
```python
# Persist intermediate results
df.cache()
df = df.filter(df["column"] > 100).select("important_column")

# Monitor skewed partitions
partition_sizes = df.rdd.glom().map(len).collect()
print(partition_sizes)
```