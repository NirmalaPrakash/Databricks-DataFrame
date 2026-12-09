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

# **Rows:** Individual records

# **Columns:** Fields / attributes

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

columns = ["ID", "Name", "Salary"]df = spark.createDataFrame(data, columns)

display(df)
```

## **Method 2: List of Lists**

```
data = [
      [101, "Arun", 50000],
      [102, "Ravi", 60000],
      [103, "Priya", 70000]
]

columns = ["ID", "Name", "Salary"]df = spark.createDataFrame(data, columns)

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
(103, "Priya", 70000)]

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

schema = StructType(
      [StructField("ID", IntegerType(), True),
      StructField("Name", StringType(), True),
      StructField("Salary", IntegerType(), True)]
)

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
