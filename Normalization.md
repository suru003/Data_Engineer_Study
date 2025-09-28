Normalization is a database design technique to reduce redundancy and improve data integrity by organizing data into multiple related tables. There are six types of normalization forms (NF), starting from 1NF (First Normal Form) to 6NF (Sixth Normal Form). Denormalization is the opposite process, where we combine tables to improve query performance at the cost of redundancy.

Let’s go over the six normalization forms and denormalization, along with examples for each step.

### **1NF (First Normal Form)**
1NF ensures that all columns contain atomic (indivisible) values, and each row is unique.

**Example Table (before 1NF):**

| Customer_ID | Customer_Name | Orders              |
|-------------|----------------|---------------------|
| 1           | Alice          | Phone, Laptop       |
| 2           | Bob            | Laptop              |
| 3           | Charlie        | Phone, Charger, Case|

This table violates 1NF because the "Orders" column contains multiple values.

**Table (after 1NF):**

| Customer_ID | Customer_Name | Orders    |
|-------------|----------------|-----------|
| 1           | Alice          | Phone     |
| 1           | Alice          | Laptop    |
| 2           | Bob            | Laptop    |
| 3           | Charlie        | Phone     |
| 3           | Charlie        | Charger   |
| 3           | Charlie        | Case      |

Here, we have atomic values in every column.

### **2NF (Second Normal Form)**
2NF builds on 1NF and removes partial dependencies, i.e., no non-prime attribute should depend on any part of a candidate key.

**Example Table (after 1NF):**

| Customer_ID | Order_ID | Orders    | Customer_Name |
|-------------|----------|-----------|---------------|
| 1           | 101      | Phone     | Alice         |
| 1           | 102      | Laptop    | Alice         |
| 2           | 103      | Laptop    | Bob           |
| 3           | 104      | Phone     | Charlie       |
| 3           | 105      | Charger   | Charlie       |
| 3           | 106      | Case      | Charlie       |

In this table, "Customer_Name" is partially dependent on "Customer_ID" but not on "Order_ID." To achieve 2NF, we split the table into two.

**Table 1 (Customer Table):**

| Customer_ID | Customer_Name |
|-------------|---------------|
| 1           | Alice         |
| 2           | Bob           |
| 3           | Charlie       |

**Table 2 (Order Table):**

| Order_ID | Customer_ID | Orders  |
|----------|-------------|---------|
| 101      | 1           | Phone   |
| 102      | 1           | Laptop  |
| 103      | 2           | Laptop  |
| 104      | 3           | Phone   |
| 105      | 3           | Charger |
| 106      | 3           | Case    |

This removes partial dependency.

### **3NF (Third Normal Form)**
3NF removes transitive dependencies, meaning no non-prime attribute should depend on another non-prime attribute.

**Example Table (after 2NF):**

| Order_ID | Customer_ID | Orders  | Customer_Address |
|----------|-------------|---------|------------------|
| 101      | 1           | Phone   | New York         |
| 102      | 1           | Laptop  | New York         |
| 103      | 2           | Laptop  | Los Angeles      |
| 104      | 3           | Phone   | Chicago          |
| 105      | 3           | Charger | Chicago          |
| 106      | 3           | Case    | Chicago          |

Here, "Customer_Address" depends on "Customer_ID" rather than "Order_ID." To achieve 3NF, split the table into two:

**Table 1 (Customer Table):**

| Customer_ID | Customer_Name | Customer_Address |
|-------------|---------------|------------------|
| 1           | Alice         | New York         |
| 2           | Bob           | Los Angeles      |
| 3           | Charlie       | Chicago          |

**Table 2 (Order Table):**

| Order_ID | Customer_ID | Orders  |
|----------|-------------|---------|
| 101      | 1           | Phone   |
| 102      | 1           | Laptop  |
| 103      | 2           | Laptop  |
| 104      | 3           | Phone   |
| 105      | 3           | Charger |
| 106      | 3           | Case    |

Now, there is no transitive dependency.

### **BCNF (Boyce-Codd Normal Form)**
BCNF is an extension of 3NF. A table is in BCNF if it is in 3NF and every determinant (a column on which some other column is fully functionally dependent) is a candidate key.

**Example:**

| Professor_ID | Department | Professor_Name |
|--------------|------------|----------------|
| 1            | Math       | Dr. Brown      |
| 2            | Physics    | Dr. Green      |
| 3            | Math       | Dr. White      |

This table is in 3NF, but not in BCNF because "Department" determines "Professor_Name" (a partial dependency). To make it BCNF, we decompose it:

**Table 1 (Department Table):**

| Department | Professor_ID |
|------------|--------------|
| Math       | 1            |
| Physics    | 2            |
| Math       | 3            |

**Table 2 (Professor Table):**

| Professor_ID | Professor_Name |
|--------------|----------------|
| 1            | Dr. Brown      |
| 2            | Dr. Green      |
| 3            | Dr. White      |

### **4NF (Fourth Normal Form)**
A table is in 4NF if it is in BCNF and has no multi-valued dependencies.

**Example:**

| Employee_ID | Skill       | Language   |
|-------------|-------------|------------|
| 1           | Python      | English    |
| 1           | Java        | English    |
| 1           | Python      | Spanish    |
| 2           | C++         | French     |
| 2           | JavaScript  | French     |

Here, Skill and Language are independent of each other but both depend on Employee_ID, creating multi-valued dependencies. To resolve it, split into two tables:

**Table 1 (Employee_Skill):**

| Employee_ID | Skill       |
|-------------|-------------|
| 1           | Python      |
| 1           | Java        |
| 2           | C++         |
| 2           | JavaScript  |

**Table 2 (Employee_Language):**

| Employee_ID | Language   |
|-------------|------------|
| 1           | English    |
| 1           | Spanish    |
| 2           | French     |

### **5NF (Fifth Normal Form)**
A table is in 5NF if it is in 4NF and cannot be decomposed further into any smaller tables without loss of data.

**Example:**

Consider a table with three attributes:

| Student_ID | Course_ID | Professor_ID |
|------------|-----------|--------------|
| 1          | 101       | 201          |
| 2          | 102       | 202          |
| 1          | 102       | 203          |

In this table, Student, Course, and Professor are related to each other but not directly. The relationship must be broken down to prevent unnecessary complexity.

**Table 1 (Student_Course):**

| Student_ID | Course_ID |
|------------|-----------|
| 1          | 101       |
| 1          | 102       |
| 2          | 102       |

**Table 2 (Course_Professor):**

| Course_ID | Professor_ID |
|-----------|--------------|
| 101       | 201          |
| 102       | 202          |
| 102       | 203          |

Now, we avoid redundancy while maintaining data integrity.

### **6NF (Sixth Normal Form)**
6NF is concerned with temporal data, handling databases with time-variant data. It's rarely used outside of highly specific cases (e.g., government databases).

### **Denormalization**
Denormalization is the process of combining tables to reduce complex joins and improve read performance, often at the cost of data redundancy.

**Example (denormalized):**

| Customer_ID | Customer_Name | Customer_Address | Order_ID | Orders  |
|-------------|---------------|------------------|----------|---------|
| 1           | Alice         | New York         | 101      | Phone   |
| 1           | Alice         | New York         | 102      | Laptop  |
| 2           | Bob           | Los Angeles      | 103      | Laptop  |
| 3           | Charlie       | Chicago          | 104      | Phone   |

Here, we've combined multiple normalized tables to improve query performance.

---

In practice, normalization and denormalization have trade-offs:
- **Normalization** improves data consistency and reduces redundancy, but can slow down read queries due to joins.
- **Denormalization** improves query performance but introduces redundancy and increases the risk of data anomalies.

Real-world use case: In an e-commerce system like Macy’s, highly normalized tables are used for backend data storage (reducing redundancy). In contrast, denormalized tables are often used in data warehouses for reporting and analytics, enabling faster data retrieval

.