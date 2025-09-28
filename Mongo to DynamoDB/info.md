### In-depth and Quantitative Reasons for Migrating from MongoDB to DynamoDB

---

#### **Why the Migration from MongoDB to DynamoDB?**

The decision to migrate from MongoDB to DynamoDB was based on several **performance, scalability, and architecture considerations** that align with the operational needs of a platform like **CodeSignal** used by **Uber**:

1. **Scalability & Global Distribution:**
   - **MongoDB** supports sharding and replication, but **DynamoDB** offers **built-in global tables** with automated replication across multiple regions, making it ideal for **globally distributed applications**.
   - Uber needed a solution that would handle **high concurrency and low latency** globally, and DynamoDB’s **auto-scaling capabilities** allow seamless handling of fluctuating workloads without manual intervention.
   - DynamoDB can scale up to handle **millions of requests per second**, while MongoDB would require **manual tuning and sharding** to achieve similar performance, adding more operational overhead.

2. **Performance under Load:**
   - **DynamoDB** provides **single-digit millisecond response times** under most workloads, with consistent performance as the dataset grows, making it better suited for real-time assessment platforms where **low-latency data access** is critical.
   - MongoDB performance can degrade with **large datasets**, especially with complex queries that require multiple joins or large aggregates.

3. **Operational Overhead:**
   - MongoDB requires manual management of **replication, sharding, and failover**, while DynamoDB provides **fully managed** services, reducing the operational complexity.
   - **DynamoDB’s on-demand capacity mode** allowed us to scale the database automatically based on traffic, reducing the need for manual scaling.

4. **Cost Efficiency:**
   - DynamoDB offers a **pay-per-request pricing model**, meaning we only paid for the actual reads and writes, which was more cost-efficient for workloads that had **spikes in usage**.
   - MongoDB would have required **managing clusters with reserved capacity**, which increases costs for peak capacity even during off-peak times.

5. **Built-in Availability and Fault Tolerance:**
   - DynamoDB’s **multi-region replication** with **99.999% availability SLA** ensures the highest levels of fault tolerance, which was essential for ensuring **continuous assessment availability** globally.
   - DynamoDB’s **automatic backups** and **point-in-time recovery** provide better disaster recovery capabilities compared to the **manual backup processes** required in MongoDB.

6. **DynamoDB's Integration with AWS Services:**
   - Integration with other **AWS services** (such as **Lambda, S3, and CloudWatch**) provides better opportunities for building a **serverless architecture** and event-driven processes.
   - **MongoDB** lacks seamless integration with native AWS services, requiring more **custom code** to integrate with external services like S3 or Lambda.

---

### **How I Executed the MongoDB to DynamoDB Migration**

To execute the migration, I focused on several technical strategies:

1. **Data Segmentation and Chunking:**
   - DynamoDB imposes a **400KB limit on item size**, whereas MongoDB is more flexible with document sizes.
   - I wrote a Python script to **segment larger documents** (e.g., `answerchecker.js` files, `question banks`) into **smaller chunks** and store them across multiple DynamoDB items. The segmentation was done such that these parts could be reconstructed during query retrieval.

2. **Data Transformation:**
   - MongoDB uses **BSON** format, while DynamoDB uses **JSON-like document structure**. I had to write data transformation scripts to convert **MongoDB BSON objects** into **DynamoDB-friendly JSON** with the appropriate formatting.

3. **Batch Write for Efficiency:**
   - DynamoDB allows **BatchWriteItem** operations to insert multiple items at once, which was necessary to speed up the migration process. MongoDB’s `find()` was used to fetch data in chunks, and DynamoDB’s **batch operations** were used to insert data.

4. **Handling Schema Differences:**
   - While MongoDB allows **schemaless documents**, DynamoDB’s schema is more rigid, especially regarding **partition keys and sort keys**. I mapped MongoDB fields to DynamoDB’s **partition and sort key schema** during the migration.
   
5. **Automation with Python (Boto3 Library):**
   - I utilized the **Boto3 library** (AWS SDK for Python) to automate the entire migration process. Below is a simplified version of the code:

---

### **Sample Code: MongoDB to DynamoDB Migration**

```python
import boto3
from pymongo import MongoClient
from boto3.dynamodb.conditions import Key
import json
import math

# Initialize MongoDB client
mongo_client = MongoClient('mongodb://<mongo_uri>')
mongo_db = mongo_client['assessment_db']
mongo_collection = mongo_db['questions']

# Initialize DynamoDB client
dynamodb = boto3.resource('dynamodb', region_name='us-west-2')
dynamo_table = dynamodb.Table('Questions')

# DynamoDB batch write function
def batch_write_to_dynamo(items):
    with dynamo_table.batch_writer() as batch:
        for item in items:
            batch.put_item(Item=item)

# Function to split large MongoDB documents for DynamoDB's 400KB limit
def split_large_document(document, size_limit=400 * 1024):
    document_str = json.dumps(document)
    doc_size = len(document_str.encode('utf-8'))
    
    if doc_size > size_limit:
        # Calculate how many parts are needed
        parts = math.ceil(doc_size / size_limit)
        split_documents = []
        
        # Splitting the document into smaller chunks
        for i in range(parts):
            start = i * size_limit
            end = (i + 1) * size_limit
            split_doc = document_str[start:end]
            split_documents.append({
                'id': document['_id'],
                'part': i,
                'total_parts': parts,
                'document_part': split_doc
            })
        
        return split_documents
    else:
        return [document]

# Iterate through MongoDB collection and migrate to DynamoDB
def migrate_data():
    items_batch = []
    
    for mongo_doc in mongo_collection.find():
        # Split document if necessary
        split_docs = split_large_document(mongo_doc)
        
        for doc in split_docs:
            dynamo_item = {
                'id': str(mongo_doc['_id']),
                'question': doc['document_part'],
                'part': doc.get('part', 0),
                'total_parts': doc.get('total_parts', 1)
            }
            items_batch.append(dynamo_item)
        
        # Batch write when batch size is big enough or end of data
        if len(items_batch) >= 25:
            batch_write_to_dynamo(items_batch)
            items_batch.clear()

    # Write any remaining items in the batch
    if items_batch:
        batch_write_to_dynamo(items_batch)

# Start the migration
if __name__ == "__main__":
    migrate_data()
```

---

### **Technical Breakdown of the Code**

1. **MongoDB Client Initialization**: We first initialize the MongoDB client using the **pymongo** library, connecting to the MongoDB database where the questions are stored.

2. **DynamoDB Client Initialization**: The **boto3 DynamoDB client** is initialized to interact with DynamoDB. The `Table()` method points to the specific DynamoDB table where the data will be stored.

3. **Batch Write Operation**: DynamoDB supports batch operations to insert multiple records at once. The **`batch_writer()`** method is used to handle these batch operations.

4. **Splitting Large Documents**: Since DynamoDB limits item size to **400KB**, we use a custom function **`split_large_document()`** to split MongoDB documents larger than this size into smaller chunks that can be safely stored in DynamoDB.

5. **Migration Logic**: The script iterates over the **MongoDB collection**, fetches the documents, and splits them (if necessary). Each document is transformed into the appropriate format for DynamoDB and inserted in batches using **`batch_write_to_dynamo()`**.

6. **Data Integrity**: The script ensures that **large documents** are stored in multiple parts with a unique identifier and part number, allowing them to be reconstructed when queried.

---

### **Challenges and Technical Complexities**

1. **Handling DynamoDB’s 400KB Size Limit**:
   - The **segmentation logic** in the code addresses this by chunking large documents, which is necessary due to the complex nature of questions and answer checkers in the dataset.
   
2. **Schema Transformation**:
   - MongoDB’s **schemaless** nature made it flexible, but DynamoDB requires a **partition key** (and optionally a **sort key**). We had to re-engineer the schema by assigning appropriate keys in DynamoDB for efficient querying and retrieval.

3. **Optimizing Performance**:
   - The **batch write operation** in DynamoDB was used to ensure efficient migration. DynamoDB allows up to **25 items per batch write**, and exceeding this limit would result in a performance hit.

4. **Global Scalability**:
   - One of the key reasons for the migration was DynamoDB’s **global tables**, which automatically replicate data across multiple regions, ensuring **low-latency access** for users from different geographical regions.