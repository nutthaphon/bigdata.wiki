## MongoDB Spark Connector Python Guide
### [Reference](https://docs.mongodb.com/spark-connector/current/python-api/)

Download required driver here:
* [Java Driver](https://github.com/nutthaphon/bigdata/blob/master/spark/spark-2.4.3-bin-hadoop2.7/jars/mongo-java-driver-3.10.2.jar)

* [Spark Connector Driver](https://github.com/nutthaphon/bigdata/blob/master/spark/spark-2.4.3-bin-hadoop2.7/jars/mongo-spark-connector_2.11-2.4.1.jar)
***

Place those two drivers jars file into $SPARK_HOME/jars directory.

THen compress that jars directory to zip file.
```sh
cd $SPARK_HOME/jars
zip ../spark-jars.zip *.jar
```
>For Some reason zip command may not found on a running server, please use other familiar programs you like i.e. WinZip or 7Zip

Update existing spark driver files in Hadoop System with this new one.
```sh
cd $SPARK_HOME
hdfs dfs -put spark-jars.zip
```
That zip file is place in home directory of spark user (/user/spark)
```sh
hdfs dfs -ls /user/spark
```
Change file permission to worldwide full access (it's for testing do not worry)
```sh
hdfs dfs -chmod 0777 /user/spark/spark-jars.zip
```
### Method A: Use PySpark session
```sh
./bin/pyspark --conf "spark.mongodb.input.uri=mongodb://dataeng:dataeng@mongodb/fpoinsight.peoples?readPreference=primaryPreferred" \
               --conf "spark.mongodb.output.uri=mongodb://dataeng:dataeng@mongodb/fpoinsight.peoples" \
               --packages org.mongodb.spark:mongo-spark-connector_2.11:2.4.1
```
```python
people = spark.createDataFrame([("Bilbo Baggins",  50), ("Gandalf", 1000), ("Thorin", 195), ("Balin", 178), ("Kili", 77),   ("Dwalin", 169), ("Oin", 167), ("Gloin", 158), ("Fili", 82), ("Bombur", None)], ["name", "age"])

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
***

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
