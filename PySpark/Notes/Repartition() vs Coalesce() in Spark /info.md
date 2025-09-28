## ✅ Spark repartition() vs coalesce() 
***
repartition() is used to increase or decrease the RDD, Data Frame, Dataset partitions whereas the coalesce() is used to only decrease the number of partitions in an efficient way.

✅Repartition triggers a full shuffle of data and distributes the data evenly over the number of partitions and can be used to increase and decrease the partition count. 

Coalesce is typically used for reducing the number of partitions and does not require a shuffle. According to the inline documentation of coalesce you can use coalesce to increase the number of partitions but you must set the **shuffle** argument to true. 

### Please note that unlike repartition, coalesce does not guarantee equal partitions.

### 🔑 When to Use What and Why?
There is no general rule of thumb as to whether to use repartition or coalesce. Depending upon the transformations and the computations, repartition can be expensive as it involves a full reshuffle of the data across the cluster. Repartition also guarantees that the data distribution in the partition is roughly the same size. However, if data distribution is not a concern, then coalesce can be a good option to reduce the number of partitions as it avoids reshuffling, leading to faster computation but uneven data distribution in the partitions.

