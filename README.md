# Databricks-DataFrame
DataFrame in Pyspark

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

# **Rows**

Individual records

# **Columns**

Fields / attributes

Each row represents a customer. Each column represents a customer attribute.

## **2. How to create a DataFrame in Databricks**

Let's create a DataFrame using PySpark.

**Step 1: Create sample data**

```
data = [    (101, "Arun", "Bangalore", 50000),    (102, "Ravi", "Chennai", 60000),    (103, "Priya", "Hyderabad", 70000),    (104, "Kumar", "Bangalore", 45000)]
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

**df**

DataFrame

| CustomerID | Name  | City      | Salary |
| ---------- | ----- | --------- | ------ |
| 101        | Arun  | Bangalore | 50000  |
| 102        | Ravi  | Chennai   | 60000  |
| 103        | Priya | Hyderabad | 70000  |
| 104        | Kumar | Bangalore | 45000  |

Illustrative DataFrame output

## **3. Important DataFrame operations**

These are commonly used in real-world Data Engineering projects.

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

## **4. DataFrame vs SQL Server Table**

Since you have SQL Server experience, this comparison is important.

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

For example:

**SQL Server**

```
SELECT *
FROM Customers
WHERE Salary > 50000;
```

**PySpark**

```
df.filter(df.Salary > 50000).show()
```

Both perform the same logical filtering operation.

## **5. How DataFrames work in a real-world Azure Data Engineering project**

Consider a banking project.

**Source data**

CSV / JSON / Parquet / SQL Server

**Read data into DataFrame**

PySpark: spark.read

**Transform DataFrame**

Filter, Join, GroupBy, Remove duplicates, Handle NULLs

**Write DataFrame**

Delta Lake / Parquet

**Gold Layer**

Business-ready banking analytics

For example, you might read SBI banking transactions into a DataFrame, remove duplicate transactions, calculate total transactions per customer, and save the result as a Delta table.

## **6. Important concepts to understand**

As a Data Engineer, remember these five concepts:

1. **DataFrame:** Distributed data organized into rows and columns.
2. **Schema:** Defines column names and their data types.
3. **Transformation:** Operations such as filter, select, join and groupBy.
4. **Action:** Operations such as show(), count() and collect().
5. **Lazy Evaluation:** Spark generally does not execute transformations immediately. It builds an execution plan and executes it when an action is triggered.
