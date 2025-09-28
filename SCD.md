Slowly Changing Dimensions (SCD) are a critical concept in data warehousing, particularly in handling dimensional data that changes over time. There are several types of SCDs, each with its use cases. Here’s a comprehensive overview of the different SCD types along with real-world examples:

### 1. Type 0: Passive Method
**Definition**: No changes are tracked. The dimension is fixed and does not change once created.

**Example**: A customer dimension that captures the original values of customer attributes without tracking any changes. If a customer's address changes, it is not recorded.

### 2. Type 1: Overwrite
**Definition**: The old value is replaced with the new value. Historical data is not retained.

**Example**: A product dimension where the product description is updated (e.g., changing "Red T-Shirt" to "Blue T-Shirt"). The old description is lost, and only the current description is stored.

### 3. Type 2: Add New Row
**Definition**: A new record is created for each change, allowing historical data to be preserved. This is done by adding effective date columns.

**Example**: A customer changes their last name. Instead of overwriting the existing record, a new row is added with the new last name, along with the effective date and possibly an "active" flag. This allows tracking of the customer's history.

| CustomerID | LastName  | StartDate | EndDate   |
|------------|-----------|-----------|-----------|
| 1          | Smith     | 2020-01-01| 2022-01-01|
| 1          | Johnson   | 2022-01-02| NULL      |

### 4. Type 3: Add New Column
**Definition**: A limited history is tracked by adding new columns to the existing record.

**Example**: A customer dimension that tracks the previous and current values of a customer's status. For instance, if a customer moves from "Active" to "Inactive," the new record would have a column for "Previous Status."

| CustomerID | CurrentStatus | PreviousStatus |
|------------|---------------|-----------------|
| 1          | Inactive      | Active          |

### 5. Type 4: Historical Table
**Definition**: The current dimension is stored in one table, while historical changes are stored in a separate history table.

**Example**: A product dimension that maintains the current product details in one table and all historical changes in another table. When a product's price changes, the new price goes to the current table, and the old price goes to the history table.

- **Current Product Table**:

| ProductID | ProductName  | CurrentPrice |
|-----------|--------------|---------------|
| 101       | Widget A     | $20           |

- **Product History Table**:

| ProductID | ProductName  | OldPrice | ChangeDate  |
|-----------|--------------|----------|-------------|
| 101       | Widget A     | $15      | 2022-01-01  |

### 6. Type 5: Hybrid Approach
**Definition**: Combines the features of Type 1 and Type 2. This method allows tracking of historical data while maintaining certain current attributes.

**Example**: A customer dimension that keeps the current address in the main table and also tracks changes over time in a history table, with specific columns for previous addresses.

### 7. Type 6: Historical with Type 2 Attributes
**Definition**: Combines the features of Type 1 and Type 2, allowing tracking of changes for certain attributes while maintaining the current state.

**Example**: A product dimension where some attributes (like product name) are overwritten (Type 1), while others (like price) create new rows (Type 2) to maintain historical pricing data.

### 8. Type 7: Type 1 and Type 2 Combined
**Definition**: Similar to Type 6, but it adds the ability to update some attributes as Type 1 while others are tracked as Type 2.

**Example**: In an employee dimension, you might store the current job title (Type 1) but maintain a history of salary changes (Type 2) in a separate column.

---

### Summary of Use Cases:
- **Type 0**: When historical tracking is unnecessary (e.g., fixed dimension values).
- **Type 1**: For dimensions where historical values are not important (e.g., product descriptions).
- **Type 2**: For dimensions where it’s critical to maintain a full history (e.g., customer data).
- **Type 3**: When you need limited historical tracking (e.g., customer status).
- **Type 4**: For maintaining clear separation between current and historical data (e.g., product pricing).
- **Type 5**: When a combination of current and historical data is needed (e.g., customer addresses).
- **Type 6 and 7**: For complex scenarios where both current and historical data must be tracked for different attributes.

These SCD types help in designing robust data warehouses that accommodate the changing nature of business data while ensuring the integrity and historical accuracy of that data.