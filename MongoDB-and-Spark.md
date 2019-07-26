## MongoDB Spark Connector Python Guide
### [Reference](https://docs.mongodb.com/spark-connector/current/python-api/)

Download required driver here:
* [Java Driver](https://github.com/nutthaphon/bigdata/blob/master/spark/spark-2.4.3-bin-hadoop2.7/jars/mongo-java-driver-3.10.2.jar)

* [Spark Connector Driver](https://github.com/nutthaphon/bigdata/blob/master/spark/spark-2.4.3-bin-hadoop2.7/jars/mongo-spark-connector_2.11-2.4.1.jar)
***

### Method A: Use PySpark session
```sh
./bin/pyspark --conf "spark.mongodb.input.uri=mongodb://dataeng:dataeng@mongodb/fpoinsight.peoples?readPreference=primaryPreferred" \
               --conf "spark.mongodb.output.uri=mongodb://dataeng:dataeng@mongodb/fpoinsight.peoples" \
               --packages org.mongodb.spark:mongo-spark-connector_2.11:2.4.1
```
```python
people = spark.createDataFrame([("Bilbo Baggins",  50), ("Gandalf", 1000), ("Thorin", 195), ("Balin", 178), ("Kili", 77),   ("Dwalin", 169), ("Oin", 167), ("Gloin", 158), ("Fili", 82), ("Bombur", None)], ["name", "age"])

people.write.format("com.mongodb.spark.sql.DefaultSource").mode("append").save()
people.write.format("com.mongodb.spark.sql.DefaultSource").mode("append").option("database","fpoinsight").option("collection", "contacts").save()
```
***
### Method B: Use Python 
```python
from pyspark.sql import SparkSession

my_spark = SparkSession \
    .builder \
    .appName("myApp") \
    .config("spark.mongodb.input.uri", "mongodb://dataeng:dataeng@mongodb/fpoinsight.peoples") \
    .config("spark.mongodb.output.uri", "mongodb://dataeng:dataeng@mongodb/fpoinsight.peoples") \
    .getOrCreate()

people = my_spark.createDataFrame([("Bilbo Baggins",  50), ("Gandalf", 1000), ("Thorin", 195), ("Balin", 178), ("Kili", 77),   ("Dwalin", 169), ("Oin", 167), ("Gloin", 158), ("Fili", 82), ("Bombur", None)], ["name", "age"])
```


```python
people.write.format("com.mongodb.spark.sql.DefaultSource").mode("append").save()
people.write.format("com.mongodb.spark.sql.DefaultSource").mode("append").option("database","fpoinsight").option("collection", "contacts").save()


df = spark.read.format("com.mongodb.spark.sql.DefaultSource").load()
df.printSchema()

df = spark.read.format("com.mongodb.spark.sql.DefaultSource").option("uri","mongodb://dataeng:dataeng@mongodb/fpoinsight.fruit").load()
df.printSchema()

pipeline = "{'$match': {'type': 'apple'}}"
df = spark.read.format("com.mongodb.spark.sql.DefaultSource").option("uri","mongodb://dataeng:dataeng@mongodb/fpoinsight.fruit").option("pipeline", pipeline).load()
df.show()
```
