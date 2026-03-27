# 🚀 PySpark Cheat Sheet for Data Engineers

A complete and practical **PySpark quick reference guide** covering everything from DataFrame creation to advanced transformations and SQL queries.

---

## 📌 Table of Contents

* [Setup](#-setup)
* [Create DataFrame](#-create-dataframe)
* [Reading & Writing Data](#-reading--writing-data)
* [Column Operations](#-column-operations)
* [Filtering](#-filtering)
* [Data Cleaning](#-data-cleaning)
* [Aggregation & Grouping](#-aggregation--grouping)
* [Joins](#-joins)
* [Date & Time Functions](#-date--time-functions)
* [Math Functions](#-math-functions)
* [String Functions](#-string-functions)
* [Window Functions](#-window-functions)
* [Array Functions](#-array-functions)
* [Spark SQL](#-spark-sql)

---

## ⚙️ Setup

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("PySpark CheatSheet") \
    .getOrCreate()
```

---

## 📊 Create DataFrame

### 👉 Default Schema

```python
data = [(1, "Alice", 29), (2, "Bob", 35)]
df = spark.createDataFrame(data, ["id", "name", "age"])
df.show()
```

### 👉 Explicit Schema

```python
from pyspark.sql.types import *

schema = StructType([
    StructField("id", IntegerType(), True),
    StructField("name", StringType(), True),
    StructField("age", IntegerType(), True)
])

df = spark.createDataFrame(data, schema)
df.printSchema()
```

### 👉 From Dictionary

```python
data = [{"id": 1, "name": "Alice"}, {"id": 2, "name": "Bob"}]
df = spark.createDataFrame(data)
```

---

## 📂 Reading & Writing Data

### 📥 Read Files

```python
df = spark.read.csv("file.csv", header=True, inferSchema=True)
df = spark.read.json("file.json")
```

### 📤 Write Files

```python
df.write.mode("overwrite").csv("output/")
df.write.parquet("output_parquet/")
df.write.json("output_json/")
```

---

## 🧱 Column Operations

### Select

```python
df.select("name", "age")
```

### Rename

```python
df.withColumnRenamed("name", "full_name")
```

### Add Column

```python
from pyspark.sql.functions import col

df = df.withColumn("salary_bonus", col("salary") * 1.1)
```

### Drop Column

```python
df.drop("age")
```

---

## 🔍 Filtering

```python
from pyspark.sql.functions import col

df.filter(col("age") > 30)
df.filter((col("age") > 25) & (col("dept") == "IT"))
df.filter(col("name").startswith("A"))
df.filter(col("dept").isin(["IT", "HR"]))
```

---

## 🧹 Data Cleaning

```python
df.dropDuplicates()
df.dropna()
df.fillna({"age": 0})
df.distinct()
```

---

## 📈 Aggregation & Grouping

```python
from pyspark.sql.functions import *

df.groupBy("dept").agg(
    count("*").alias("count"),
    avg("salary").alias("avg_salary"),
    max("salary").alias("max_salary")
)
```

---

## 🔗 Joins

```python
df1.join(df2, on="id", how="inner")
df1.join(df2, on="id", how="left")
```

---

## 📅 Date & Time Functions

```python
from pyspark.sql.functions import *

df.withColumn("date", to_date("date_str", "yyyy-MM-dd"))
df.withColumn("year", year("date"))
df.withColumn("next_day", next_day("date", "Monday"))
df.withColumn("current_time", current_timestamp())
```

---

## ➗ Math Functions

```python
from pyspark.sql.functions import *

df.withColumn("sum", col("a") + col("b"))
df.withColumn("sqrt", sqrt("value"))
df.withColumn("log", log("value"))
```

---

## 🔤 String Functions

```python
from pyspark.sql.functions import *

df.withColumn("upper", upper("name"))
df.withColumn("length", length("name"))
df.withColumn("concat", concat_ws(" ", "first", "last"))
df.withColumn("trimmed", trim("name"))
```

---

## 🪟 Window Functions

```python
from pyspark.sql.window import Window
from pyspark.sql.functions import row_number

window = Window.partitionBy("dept").orderBy("salary")

df.withColumn("rank", row_number().over(window))
```

---

## 📚 Array Functions

```python
from pyspark.sql.functions import *

df.withColumn("arr", array("col1", "col2"))
df.withColumn("size", size("arr"))
df.withColumn("explode", explode("arr"))
```

---

## 🧠 Spark SQL

### Temp View

```python
df.createOrReplaceTempView("employees")

spark.sql("SELECT * FROM employees").show()
```

### SQL Query

```python
spark.sql("""
SELECT dept, AVG(salary)
FROM employees
GROUP BY dept
""")
```

---

## 💡 Key Highlights

* Covers **end-to-end PySpark workflow** 
* Includes **DataFrames, SQL, transformations, and functions** 
* Designed for **Data Engineers & Big Data Developers**

---

## ⭐ Pro Tips

* Use **Parquet** for better performance
* Prefer **DataFrame API over RDD**
* Use **broadcast joins** for small datasets
* Cache frequently used DataFrames

---

## 📌 Conclusion

This cheat sheet provides a **quick yet powerful reference** to master PySpark efficiently. Whether you're preparing for interviews or building pipelines, this guide will help you move faster and write cleaner code.

---

### 🔥 Happy Learning PySpark!
