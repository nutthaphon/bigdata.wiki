```console
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /__ / .__/\_,_/_/ /_/\_\   version 2.4.3
      /_/

Using Python version 3.6.8 (default, Jan 14 2019 11:02:34)
SparkSession available as 'spark'.
>>> import datetime
>>> print(datetime.datetime.now())
2019-07-30 10:08:06.037406
>>>
>>># จังหวะอ่าน file 195MB จาก Hadoop (ใช้เวลา 34 วินาที)
>>>
>>> print(datetime.datetime.now())
2019-07-30 10:08:26.240646
>>> df = spark.read.format("com.databricks.spark.xml").option("rowTag", "ContentRecordGroup").load("xmlfile/huge.xml")
>>> print(datetime.datetime.now())
2019-07-30 10:09:00.407232
>>>
>>>
>>>
>>>
>>># จังหวะ Save Dataframe ของ file 195MB เข้า MongoDB (ใช้เวลา 50 วินาที)
>>>
>>> print(datetime.datetime.now())
2019-07-30 10:09:23.644726
>>> df.write.format("com.mongodb.spark.sql.DefaultSource").mode("append").option("database","fpoinsight").option("collection", "ds_smd").save()
>>> print(datetime.datetime.now())
2019-07-30 10:10:13.994184
>>>
>>>
```