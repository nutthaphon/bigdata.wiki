HDFS HA or Standby NameNode


[An original document](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithNFS.html)

```xml

<!-- 
hdfs-site.xml

dfs.nameservices - the logical name for this new nameservice 
Comma-separated list of nameservices.
-->
<property>
  <name>dfs.nameservices</name>
  <value>myclusterex</value>
</property>	

<!-- 
dfs.ha.namenodes.[nameservice ID] - unique identifiers for each NameNode in the nameservice 
The prefix for a given nameservice, contains a comma-separated list of namenodes for a given nameservice (eg EXAMPLENAMESERVICE). Unique identifiers for each NameNode in the nameservice, delimited by commas. This will be used by DataNodes to determine all the NameNodes in the cluster. For example, if you used “mycluster” as the nameservice ID previously, and you wanted to use “nn1” and “nn2” as the individual IDs of the NameNodes, you would configure a property dfs.ha.namenodes.mycluster, and its value "nn1,nn2".
-->
<property>
  <name>dfs.ha.namenodes.myclusterex</name>
  <value>nn1,nn2</value>
</property>
...

<!-- 
dfs.namenode.rpc-address.[nameservice ID].[name node ID] - the fully-qualified RPC address for each NameNode to listen on
RPC address that handles all clients requests. In the case of HA/Federation where multiple namenodes exist, the name service id is added to the name e.g. dfs.namenode.rpc-address.ns1 dfs.namenode.rpc-address.EXAMPLENAMESERVICE The value of this property will take the form of nn-host1:rpc-port. The NameNode's default RPC port is 8020.
-->

<property>
  <name>dfs.namenode.rpc-address.myclusterex.nn1</name>
  <value>hdmaster1:8020</value>
</property>
<property>
  <name>dfs.namenode.rpc-address.myclusterex.nn2</name>
  <value>hdmaster2:8020</value>
</property>

<!-- 
dfs.namenode.http-address.[nameservice ID].[name node ID] - the fully-qualified HTTP address for each NameNode to listen on
The address and the base port where the dfs namenode web ui will listen on.
Note: If you have Hadoop’s security features enabled, you should also set the https-address similarly for each NameNode.
-->
<property>
  <name>dfs.namenode.http-address.myclusterex.nn1</name>
  <value>hdmaster1:9870</value>
</property>
<property>
  <name>dfs.namenode.http-address.myclusterex.nn2</name>
  <value>hdmaster2:9870</value>
</property>

<!-- 
dfs.namenode.shared.edits.dir - the location of the shared storage directory 
A directory on shared storage between the multiple namenodes in an HA cluster. This directory will be written by the active and read by the standby in order to keep the namespaces synchronized. This directory does not need to be listed in dfs.namenode.edits.dir above. It should be left empty in a non-HA cluster.
ex. on hdmaster1
-->
<property>
  <name>dfs.namenode.shared.edits.dir</name>
  <value>file:///hadoop/ha-name-dir-shared</value>
</property>

<!--
dfs.client.failover.proxy.provider.[nameservice ID] - the Java class that HDFS clients use to contact the Active NameNode
The prefix (plus a required nameservice ID) for the class name of the configured Failover proxy provider for the host. For more detailed information, please consult the "Configuration Details" section of the HDFS High Availability documentation.
-->
<property>
  <name>dfs.client.failover.proxy.provider.myclusterex</name>
  <value>org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider</value>
</property>

<!--
dfs.ha.fencing.methods - a list of scripts or Java classes which will be used to fence the Active NameNode during a failover
A list of scripts or Java classes which will be used to fence the Active NameNode during a failover. See the HDFS High Availability documentation for details on automatic HA configuration.
-->
<property>
   <name>dfs.ha.fencing.methods</name>
   <value>sshfence</value>
</property>
<property>
   <name>dfs.ha.fencing.ssh.private-key-files</name>
   <value>/home/hadoop/.ssh/id_rsa</value>
</property>
<property>
  <name>dfs.ha.fencing.ssh.connect-timeout</name>
  <value>30000</value>
</property>

```

``` xml
<!-- 
core-site.xml 
The name of the default file system. A URI whose scheme and authority determine the FileSystem implementation. The uri's scheme determines the config property (fs.SCHEME.impl) naming the FileSystem implementation class. The uri's authority is used to determine the host, port, etc. for a filesystem.
-->

<property>
  <name>fs.defaultFS</name>
  <value>hdfs://myclusterex:8020</value>
</property>

```
``` sh
# Only fresh HDFS run command on Master
hdfs namenode -format

# Formated HDFS run command on unformated NameNode
hdfs namenode -initializeSharedEdits
hdfs namenode -bootstrapStandby
 
# Start Standby NameNode
# And try to visit web url http://0.0.0.0:9871
hdfs --daemon start namenode

# All NameNode is standby mode when started 
# hdfs haadmin -ns myclusterex
#    [-transitionToActive <serviceId>]
#    [-transitionToStandby <serviceId>]
#    [-failover [--forcefence] [--forceactive] <serviceId> <serviceId>]
#    [-getServiceState <serviceId>]
#    [-getAllServiceState]
#    [-checkHealth <serviceId>]
#    [-help <command>]

hdfs haadmin -ns myclusterex -getAllServiceState
hdfs haadmin -ns myclusterex -getServiceState nn1
hdfs haadmin -ns myclusterex -getServiceState nn2
hdfs haadmin -ns myclusterex -checkHealth nn1
hdfs haadmin -ns myclusterex -transitionToActive nn1
hdfs haadmin -ns myclusterex -transitionToStandby nn1
hdfs haadmin -ns myclusterex -failover nn1 nn2   --Failover from nn1 to nn2 successful



################## Special Case for NameNode Error: Gap in transactions ##################
# Active
hadoop namenode -recover
hdfs --daemon start namenode; /java/bin/jps
hdfs dfsadmin -safemode enter
# test http://0.0.0.0:9870/

# Standby
hdfs namenode -bootstrapStandby 

# Active
hdfs dfsadmin -safemode leave

## Now all NameNode are in standby node

#########################################################################################
```

``` sh
# Change HIVE metadata configuration


# Check current HDFS endpoint /hadoop/etc/hive-site.xml
hive --config /etc/hive/conf/conf.server --service metatool -listFSRoot
hive --config /etc/hive/conf/conf.server --service metatool -dryRun -updateLocation hdfs://hdmaster1:8020/user/hive/warehouse hdfs://hdmaster2:8020/user/hive/warehouse
# Looking for LOCATION_URI field in DBS table to update..
# Successfully updated the following locations..
# ...
# Updated 1 records in DBS table
# Looking for LOCATION field in SDS table to update..
# Successfully updated the following locations..
# ...
# Updated 5 records in SDS table

```
