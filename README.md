# **What is a DataFrame in Databricks?**

A **DataFrame in Databricks is a distributed collection of data organized into rows and columns**, similar to a table in SQL Server or a spreadsheet in Excel.

In Databricks, we primarily use **PySpark DataFrames** to read, transform, process, and write large amounts of data.

If you are familiar with SQL Server, think of a DataFrame as a SQL table that you can manipulate using Python.

## **1. Understand DataFrame with an example**

Suppose you have customer data:

| CustomerID | Name  | City      | Salary |
| ---------- | ----- | --------- | ------ |
| 101        | Arun  | Bangalore | 50000  |
| 102        | Ravi  | Chennai   | 60000  |
| 103        | Priya | Hyderabad | 70000  |
| 104        | Kumar | Bangalore | 45000  |

This data can be stored in a PySpark DataFrame.

**DataFrame structure**

- `Rows` = Individual records
- `Columns` = Fields / attributes

Each row represents a customer. Each column represents a customer attribute.

## **2. How to create a DataFrame in Databricks**

**Step 1: Create sample data**

```
data = [
      (101, "Arun", "Bangalore", 50000),
      (102, "Ravi", "Chennai", 60000),
      (103, "Priya", "Hyderabad", 70000),
      (104, "Kumar", "Bangalore", 45000)
]
```

**Step 2: Define column names**

```
columns = ["CustomerID", "Name", "City", "Salary"]
```

**Step 3: Create DataFrame**

```
df = spark.createDataFrame(data, columns)
```

Here:

- `spark` = SparkSession (entry point to Spark).
- `createDataFrame()` = Creates a DataFrame.
- `data` = Actual data.
- `columns` = Column names.
- `df` = DataFrame variable.

**Step 4: Display DataFrame**

```
display(df)
```

Output:

| CustomerID | Name  | City      | Salary |
| ---------- | ----- | --------- | ------ |
| 101        | Arun  | Bangalore | 50000  |
| 102        | Ravi  | Chennai   | 60000  |
| 103        | Priya | Hyderabad | 70000  |
| 104        | Kumar | Bangalore | 45000  |

## **Important DataFrame operations**

| Operation   | PySpark code                   | Purpose           |
| ----------- | ------------------------------ | ----------------- |
| Display     | `display(df)`                  | View data         |
| Show        | `df.show()`                    | Print records     |
| Select      | `df.select("Name")`            | Select columns    |
| Filter      | `df.filter(df.Salary > 50000)` | Filter records    |
| Add column  | `df.withColumn(...)`           | Add a column      |
| Drop column | `df.drop("Salary")`            | Remove a column   |
| Rename      | `df.withColumnRenamed(...)`    | Rename column     |
| Sort        | `df.orderBy("Salary")`         | Sort records      |
| Count       | `df.count()`                   | Count rows        |
| Schema      | `df.printSchema()`             | View data types   |
| Distinct    | `df.distinct()`                | Remove duplicates |

## **DataFrame vs SQL Server Table**

| SQL Server | PySpark / Databricks |
| ---------- | -------------------- |
| Table      | DataFrame            |
| SELECT     | select()             |
| WHERE      | filter()             |
| GROUP BY   | groupBy()            |
| ORDER BY   | orderBy()            |
| COUNT(\*)  | count()              |
| INSERT     | write operations     |
| JOIN       | join()               |

The different ways to create a PySpark DataFrame using `spark.createDataFrame()`


# **Different ways to use createDataFrame()**

| # | Input type           | Example                              |
| - | -------------------- | ------------------------------------ |
| 1 | List of tuples       | `[(1, "Arun"), (2, "Ravi")]`         |
| 2 | List of lists        | `[[1, "Arun"], [2, "Ravi"]]`         |
| 3 | List of dictionaries | `[{"id": 1, "name": "Arun"}]`        |
| 4 | Pandas DataFrame     | `spark.createDataFrame(pdf)`         |
| 5 | PySpark Row objects  | `[Row(id=1, name="Arun")]`           |
| 6 | RDD                  | `spark.createDataFrame(rdd)`         |
| 7 | RDD with schema      | `spark.createDataFrame(rdd, schema)` |

Let's understand each one.

## **Method 1: List of Tuples**

```
data = [
      (101, "Arun", 50000),
      (102, "Ravi", 60000),
      (103, "Priya", 70000)
]

columns = ["ID", "Name", "Salary"]

df = spark.createDataFrame(data, columns)

display(df)
```

## **Method 2: List of Lists**

```
data = [
      [101, "Arun", 50000],
      [102, "Ravi", 60000],
      [103, "Priya", 70000]
]

columns = ["ID", "Name", "Salary"]

df = spark.createDataFrame(data, columns)

display(df)
```

Difference: Tuples use `()` whereas lists use `[]`.

## **Method 3: List of Dictionaries**

```
data = [
      {"ID": 101, "Name": "Arun", "Salary": 50000},
      {"ID": 102, "Name": "Ravi", "Salary": 60000},
      {"ID": 103, "Name": "Priya", "Salary": 70000}
]

df = spark.createDataFrame(data)

display(df)
```
Here, dictionary keys become column names.

## **Method 4: Pandas DataFrame**

```
import pandas as pddata = {
      "ID": [101, 102, 103],
      "Name": ["Arun", "Ravi", "Priya"],
      "Salary": [50000, 60000, 70000]
}

pdf = pd.DataFrame(data)

df = spark.createDataFrame(pdf)

display(df)
```

Here, we convert a Pandas DataFrame into a PySpark DataFrame.

## **Method 5: PySpark Row Objects**

```
from pyspark.sql import Rowdata = [
      Row(ID=101, Name="Arun", Salary=50000),
      Row(ID=102, Name="Ravi", Salary=60000),
      Row(ID=103, Name="Priya", Salary=70000)
]

df = spark.createDataFrame(data)

display(df)
```

`Row()` allows you to create named records.

## **Method 6: Using RDD**

RDD stands for Resilient Distributed Dataset.

```
data = [
      (101, "Arun", 50000),
      (102, "Ravi", 60000),
      (103, "Priya", 70000)
]

rdd = spark.sparkContext.parallelize(data)

df = spark.createDataFrame(rdd, ["ID", "Name", "Salary"])

display(df)
```

Here, we first create an RDD and then convert it into a DataFrame.

## **Method 7: RDD with Explicit Schema**

This method allows you to define column names and data types.

```
from pyspark.sql.types import (StructType, StructField, IntegerType, StringType)

data = [
      (101, "Arun", 50000),
      (102, "Ravi", 60000),
      (103, "Priya", 70000)
]

schema = StructType([
      StructField("ID", IntegerType(), True),
      StructField("Name", StringType(), True),
      StructField("Salary", IntegerType(), True)
])

rdd = spark.sparkContext.parallelize(data)

df = spark.createDataFrame(rdd, schema)

display(df)
```

# **Comparison**

| Method               | Schema definition     | Usage             |
| -------------------- | --------------------- | ----------------- |
| List of tuples       | Manual or inferred    | Common            |
| List of lists        | Manual or inferred    | Common            |
| List of dictionaries | Usually inferred      | Sample data       |
| Pandas DataFrame     | Inherited from Pandas | Pandas conversion |
| Row objects          | Usually inferred      | Named records     |
| RDD                  | Manual or inferred    | Distributed data  |
| RDD + Schema         | Explicit              | Controlled schema |

**Important:** These are different input representations supported by `createDataFrame()`, not seven completely different DataFrame APIs. Some can also be combined with an explicit schema.

# **My recommendation for Data Engineers**

Prioritize these four:

1. List of tuples.
2. List of dictionaries.
3. Row objects.
4. RDD with explicit schema.

Especially learn `StructType` and `StructField` because defining schemas is important in production Databricks pipelines.

## **Important concepts to understand**

As a Data Engineer, remember these five concepts:

1. **DataFrame:** Distributed data organized into rows and columns.
2. **Schema:** Defines column names and their data types.
3. **Transformation:** Operations such as filter, select, join and groupBy.
4. **Action:** Operations such as show(), count() and collect().
5. **Lazy Evaluation:** Spark generally does not execute transformations immediately. It builds an execution plan and executes it when an action is triggered.

## For more information check here
https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframe


# **Core PySpark Imports List for Data Engineers**

In Azure Databricks, PySpark provides different modules and classes for DataFrame creation, transformations, data types, functions, dates, timestamps, window operations, and data processing.

Below is a practical import reference for your Azure Data Engineering learning.

## **1. Basic PySpark imports**

These are the most commonly used imports.

```
from pyspark.sql import SparkSession
from pyspark.sql import Row
from pyspark.sql import DataFrame
```

| Import         | Purpose                  |
| -------------- | ------------------------ |
| `SparkSession` | Entry point to Spark     |
| `Row`          | Create named row objects |
| `DataFrame`    | PySpark DataFrame class  |

**Note:** In Databricks notebooks, `spark` is generally already available. You don't need to create a SparkSession manually.

## **2. PySpark SQL Functions**

Very important

```
from pyspark.sql.functions import *
```

This imports all public functions. In production projects, explicit imports are often preferable.

Important functions:

| Function           | Purpose                             |
| ------------------ | ----------------------------------- |
| `col()`            | Reference a column                  |
| `lit()`            | Create a literal column             |
| `expr()`           | Execute SQL expressions             |
| `when()`           | Conditional logic                   |
| `otherwise()`      | Default condition                   |
| `coalesce()`       | First non-null value                |
| `isnull()`         | Check NULL                          |
| `isnotnull()`      | Check NOT NULL                      |
| `concat()`         | Combine strings                     |
| `concat_ws()`      | Combine strings with separator      |
| `substring()`      | Extract substring                   |
| `length()`         | String length                       |
| `upper()`          | Uppercase                           |
| `lower()`          | Lowercase                           |
| `trim()`           | Remove spaces                       |
| `split()`          | Split strings                       |
| `regexp_replace()` | Replace using regex                 |
| `regexp_extract()` | Extract using regex                 |
| `round()`          | Round numbers                       |
| `abs()`            | Absolute value                      |
| `sum()`            | Sum                                 |
| `avg()`            | Average                             |
| `count()`          | Count                               |
| `min()`            | Minimum                             |
| `max()`            | Maximum                             |
| `countDistinct()`  | Count unique values                 |
| `collect_list()`   | Collect values including duplicates |
| `collect_set()`    | Collect unique values               |

## **3. PySpark Data Types**

Very important

```
from pyspark.sql.types import *
```

Important data types:

| Import          | Purpose                   |
| --------------- | ------------------------- |
| `StructType`    | Define DataFrame schema   |
| `StructField`   | Define individual columns |
| `StringType`    | String                    |
| `IntegerType`   | Integer                   |
| `LongType`      | Long integer              |
| `FloatType`     | Float                     |
| `DoubleType`    | Double                    |
| `DecimalType`   | Decimal precision         |
| `BooleanType`   | True / False              |
| `DateType`      | Date                      |
| `TimestampType` | Timestamp                 |
| `ArrayType`     | Array                     |
| `MapType`       | Key-value structure       |
| `BinaryType`    | Binary data               |

Example:

```
from pyspark.sql.types import (
      StructType,
      StructField,
      IntegerType,
      StringType,
      DoubleType
)

schema = StructType([
      StructField("CustomerID", IntegerType(), True),
      StructField("Name", StringType(), True),
      StructField("Salary", DoubleType(), True)   
])
```

## **4. Date and Timestamp Functions**

```
from pyspark.sql.functions import (
      current_date,
      current_timestamp,
      to_date,
      to_timestamp,
      date_format,
      year,
      month,
      day,
      datediff,
      date_add,
      date_sub,
      months_between,
      add_months,
      last_day,
      trunc,
      date_trunc,
      unix_timestamp,
      from_unixtime
)
```

These are useful for incremental loading, CDC, audit columns and date-based transformations.

## **5. Window Functions**

Very important

```
from pyspark.sql.window import Window

from pyspark.sql.functions import (
      row_number,
      rank,
      dense_rank,
      lag,
      lead,
      first,
      last,
      sum,
      avg,
      count
)
```

| Function       | Purpose                       |
| -------------- | ----------------------------- |
| `Window`       | Define window specification   |
| `row_number()` | Assign sequential row numbers |
| `rank()`       | Assign rank with gaps         |
| `dense_rank()` | Assign rank without gaps      |
| `lag()`        | Access previous row           |
| `lead()`       | Access next row               |
| `first()`      | First value                   |
| `last()`       | Last value                    |

Example:

```
from pyspark.sql.window import Window

from pyspark.sql.functions import row_number, col

window_spec = Window.partitionBy("Department") \
                    .orderBy(col("Salary").desc())

df = df.withColumn("Rank", row_number().over(window_spec)
)
```

## **6. PySpark Streaming**

```
from pyspark.sql.functions import (window, current_timestamp, col)
```

Streaming operations generally use the DataFrame API:

```
df = spark.readStream\
          .format("cloudFiles")\
          .option("cloudFiles.format", "json")\
          .load("/mnt/landing/")
```

Important concepts:

- `readStream`
- `writeStream`
- `foreachBatch`
- `checkpointLocation`
- `trigger`
- `window`

## **7. PySpark ML and Advanced Imports**

These are useful but not required for your initial Data Engineering learning.

```
from pyspark.ml.feature import StringIndexer
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.feature import OneHotEncoder
from pyspark.ml.classification import LogisticRegression
from pyspark.ml.regression import LinearRegression
```

## **8. Delta Lake imports**

For Delta Lake operations:

```
from delta.tables import DeltaTable
```

Useful for:

- MERGE
- UPDATE
- DELETE
- UPSERT
- CDC
- Incremental loading
- SCD Type 1 and Type 2

Example:

```
from delta.tables import DeltaTable

delta_table = DeltaTable.forName(spark, "banking.silver.customers")
```

## **9. Python imports useful for PySpark Data Engineering**

These are Python libraries, not PySpark modules.

```
import os
import json
import datetime
import re
import pandas as pdfrom datetime
import date, datetime, timedelta
```

| Library    | Purpose                       |
| ---------- | ----------------------------- |
| `os`       | File and directory operations |
| `json`     | JSON processing               |
| `datetime` | Date and time processing      |
| `re`       | Regular expressions           |
| `pandas`   | Pandas DataFrame processing   |
| `logging`  | Application logging           |

# **10. Complete PySpark import cheat sheet**

You can keep this as your reference notebook in Databricks.

```
# ==========================================
# 1. PYSPARK SQL
# ==========================================
from pyspark.sql import SparkSession, Row, DataFrame


# ==========================================
# 2. PYSPARK FUNCTIONS
# ==========================================
from pyspark.sql.functions import (
      col,
      lit,
      expr,
      when,
      coalesce,
      isnull,
      isnotnull,
      concat,
      concat_ws,
      substring,
      length,
      upper,
      lower,
      trim,
      split,
      regexp_replace,
      regexp_extract,
      round,
      abs,
      sum,
      avg,
      count,
      min,
      max,
      countDistinct,
      collect_list,
      collect_set
)


# ==========================================
# 3. PYSPARK DATA TYPES
# ==========================================
from pyspark.sql.types import (
      StructType, 
      tructField,
      StringType,
      IntegerType,
      LongType,
      FloatType,
      DoubleType,
      DecimalType,
      BooleanType,
      DateType,
      TimestampType,
      ArrayType,
      MapType,
      BinaryType
)


# ==========================================
# 4. DATE AND TIME
# ==========================================
from pyspark.sql.functions import (
      current_date,
      current_timestamp,
      to_date,
      to_timestamp,
      date_format,
      year,
      month,
      dayofmonth,
      datediff,
      date_add,
      date_sub,
      months_between,
      add_months,
      last_day,
      trunc,
      date_trunc
)


# ==========================================
# 5. WINDOW FUNCTIONS
# ==========================================
from pyspark.sql.window import Window

from pyspark.sql.functions import (
      row_number,
      rank,
      dense_rank,
      lag,
      lead,
      first,
      last
)


# ==========================================
# 6. DELTA LAKE
# ==========================================
from delta.tables import DeltaTable


# ==========================================
# 7. PYTHON LIBRARIES
# ==========================================
import osimport json
```

## **11. What should you prioritize as an Azure Data Engineer?**

Based on your SQL Server and SSIS background and your Databricks learning path, I recommend this priority:

| Priority | Module                  | Importance    |
| -------- | ----------------------- | ------------- |
| 1        | `pyspark.sql.functions` | Essential     |
| 2        | `pyspark.sql.types`     | Essential     |
| 3        | DataFrame and Row       | Essential     |
| 4        | Window functions        | Essential     |
| 5        | Date and Timestamp      | Essential     |
| 6        | Delta Lake              | Essential     |
| 7        | Python JSON and OS      | High          |
| 8        | Structured Streaming    | High          |
| 9        | PySpark ML              | Low initially |

