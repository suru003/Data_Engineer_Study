To extract the day of the month, week number, day of the year, and day of the week from date strings in a PySpark DataFrame, you can use the `to_date` function along with the `date_format` function. Here's how you can achieve this:

### Solution:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import to_date, date_format

# Create Spark session
spark = SparkSession.builder.appName("Date Extraction").getOrCreate()

# Example data
data = [("2023-05-18","01 Jan 2010"), ("2023-12-31", "01 Jan 2010")]
df = spark.createDataFrame(data, ["date_str_1", "date_str_2"])

# Convert strings to date format and extract required information
df_with_dates = df.select(
    "date_str_1", 
    "date_str_2",
    to_date("date_str_1").alias("date_1"),
    to_date("date_str_2", "dd MMM yyyy").alias("date_2")
)

# Extracting the day of month, week number, day of year, and day of week
result_df = df_with_dates.select(
    "date_str_1",
    "date_str_2",
    date_format("date_1", "d").alias("day_of_month_1"),
    date_format("date_1", "w").alias("week_number_1"),
    date_format("date_1", "D").alias("day_of_year_1"),
    date_format("date_1", "u").alias("day_of_week_1"),
    date_format("date_2", "d").alias("day_of_month_2"),
    date_format("date_2", "w").alias("week_number_2"),
    date_format("date_2", "D").alias("day_of_year_2"),
    date_format("date_2", "u").alias("day_of_week_2")
)

# Show the result DataFrame
result_df.show()
```

### Explanation:
- **to_date**: Converts the string date into a date type. For `date_str_2`, you need to specify the format `dd MMM yyyy` to correctly parse the date.
- **date_format**: Used to extract specific parts of the date:
  - `"d"`: Day of the month (1-31).
  - `"w"`: Week number of the year (1-53).
  - `"D"`: Day of the year (1-366).
  - `"u"`: Day of the week (1=Monday, 7=Sunday).
  - `"M"`: Month (1-12).
  - `"MM"`: Month (01-12).
  - `"MMM"`": Month abbreviation (e.g., Jan, Feb, Mar).
  - `"MMMM"`": Month full name (e.g., January, February).
  - `"y"`: Year (e.g., 2023).
  - `"yyyy"`: Year (e.g., 2023).
  - `"HH"`: Hour in 24-hour format (00-23).
  - `"hh"`: Hour in 12-hour format (01-12).
  - `"mm"`: Minutes (00-59).
  - `"ss"`: Seconds (00-59).
  - `"S"`: Milliseconds (0-999).
  - `"E"`: Day of the week (e.g., Mon, Tue, Wed).
  - `"EEEE"`: Day of the week full name (e.g., Monday, Tuesday).

### Output:
```
+----------+-----------+------------------+-------------+--------------+--------------+------------------+-------------+--------------+--------------+
|date_str_1| date_str_2|day_of_month_1    |week_number_1|day_of_year_1 |day_of_week_1 |day_of_month_2    |week_number_2|day_of_year_2 |day_of_week_2 |
+----------+-----------+------------------+-------------+--------------+--------------+------------------+-------------+--------------+--------------+
|2023-05-18|01 Jan 2010|                18|           20|            138|             4|                1|            1|            1|             5|
|2023-12-31|01 Jan 2010|                31|           52|            365|             7|                1|            1|            1|             5|
+----------+-----------+------------------+-------------+--------------+--------------+------------------+-------------+--------------+--------------+
```

This output provides all the required date components from the specified date strings.