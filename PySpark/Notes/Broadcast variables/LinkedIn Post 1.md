https://www.linkedin.com/posts/charchit-patidar_60daysofspark-spark-learningeveryday-activity-7015911270658830336-jQBq?utm_source=share&utm_medium=member_desktop

Broadcast Join in Apache Spark : an Optimization Technique
*********************************
🔑 Broadcast join is an optimization technique in the Spark SQL engine that is used to join two DataFrames. This technique is ideal for joining a large DataFrame with a smaller one. Traditional joins take longer as they require more data shuffling and data is always collected at the driver.

👉 Spark splits up data on different nodes in a cluster so multiple computers can process data in parallel. Traditional joins are hard with Spark because the data is split.

📌 Spark Broadcast Join is an important part of the Spark SQL execution engine, With broadcast join, Spark broadcast the smaller DataFrame to all executors and the executor keeps this DataFrame in memory and the larger DataFrame is split and distributed across all executors so that Spark can perform a join without shuffling any data from the larger DataFrame as the data required for join colocated on every executor.

✅ How to configure broadcast join 

✳ We can provide the max size of DataFrame as a threshold for automatic broadcast join detection in Spark. This can be set up by using autoBroadcastJoinThreshold configuration in Spark SQL conf. Its value purely depends on the executor’s memory.

To Enable broadcast Join and Set Threshold limit of size in bytes of a dataFrame to broadcast - 
```python
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", 104857600)
```

 To Disable broadcast Join - 
```python
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", -1)
```


below code explains how broadcast join works. here I have broadcasted the small df and we can see difference between physical plan of join operation with and without broadcasting the dataframe. There is sort,shuffle and filter operations executed without broadcasting the dataframe whereas in broadcasting it is joining using BroadcastHashJoin and doesn't shuffle the data. 