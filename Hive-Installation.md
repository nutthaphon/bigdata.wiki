

login hadoop user

`hdfs dfs -mkdir /tmp`

`hdfs dfs -mkdir -p /user/hive/warehouse`

`hdfs dfs -chmod -R 777   /tmp`

`hdfs dfs -chmod g+w   /user/hive/warehouse`


***


> MySQL database
> mysql -u root -p
> pass=P@ssw0rd1

`CREATE USER 'hive'@'localhost' IDENTIFIED BY 'hive';`

`GRANT ALL PRIVILEGES ON *.* TO 'hive'@'localhost';`

`CREATE USER 'hive'@'%' IDENTIFIED BY 'hive';`

`GRANT ALL PRIVILEGES ON *.* TO 'hive'@'%';`

`CREATE USER 'hive'@'hiveserver' IDENTIFIED BY 'hive';`

`GRANT ALL PRIVILEGES ON *.* TO 'hive'@'hiveserver';`

`FLUSH PRIVILEGES;`

***

> connect with hive user on mysql server

`CREATE DATABASE metastore;`

`USE metastore;`


***


> login hive user on hiveserver

`rm /hive/lib/guava-19.0.jar`

`cp -rp /hadoop/share/hadoop/common/lib/guava-27.0-jre.jar /hive/lib`

`cp -rp /scripts/drivers/mysql-connector-java-5.1.48.jar /hive/lib`


`export HADOOP_HOME=/hadoop`

[Cloudera Topic](https://docs.cloudera.com/documentation/enterprise/6/6.3/topics/cdh_ig_hive_schema_tool.html#metastore_schema_tool): 
```
 <property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:mysql://mysql:3306/metastore?useUnicode=true&amp;characterEncoding=UTF-8</value>
 </property>
 <property>
    <name>javax.jdo.option.ConnectionDriverName</name>
    <value>com.mysql.jdbc.Driver</value>
 </property>
```
```
 <property>
    <name>system:java.io.tmpdir</name>
    <value>/tmp/hive/java</value>
 </property>
 <property>
    <name>system:user.name</name>
    <value>${user.name}</value>
 </property>
```
`/hive/bin/schematool -dbType mysql -initSchema -passWord hive -userName hive`
```
hive@hiveserver:~/bin$ ./schematool --verbose -dbType mysql -initSchema -passWord hive -userName hive
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/hive/lib/log4j-slf4j-impl-2.10.0.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/hadoop/share/hadoop/common/lib/slf4j-log4j12-1.7.25.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.apache.logging.slf4j.Log4jLoggerFactory]
Metastore connection URL:	 jdbc:mysql://mysql:3306/metastore?useUnicode=true&characterEncoding=UTF-8
Metastore Connection Driver :	 com.mysql.jdbc.Driver
Metastore connection User:	 hive
Starting metastore schema initialization to 3.1.0
Initialization script hive-schema-3.1.0.mysql.sql
Connecting to jdbc:mysql://mysql:3306/metastore?useUnicode=true&characterEncoding=UTF-8
Connected to: MySQL (version 5.5.5-10.5.2-MariaDB-1:10.5.2+maria~bionic)
Driver: MySQL Connector Java (version mysql-connector-java-5.1.48 ( Revision: 29734982609c32d3ab7e5cac2e6acee69ff6b4aa ))
Transaction isolation: TRANSACTION_READ_COMMITTED
```
```
./hive --verbose --service metastore
2020-04-12 04:34:26: Starting Hive Metastore Server
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/hive/lib/log4j-slf4j-impl-2.10.0.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/hadoop/share/hadoop/common/lib/slf4j-log4j12-1.7.25.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.apache.logging.slf4j.Log4jLoggerFactory]
Starting hive metastore on port 9083
```


link
***

https://cwiki.apache.org/confluence/display/Hive/AdminManual+Configuration
