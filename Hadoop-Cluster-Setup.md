## OS account recommended.
| Username | Usage | Notes |
| ------ | ------ |------ |
|hdfs|HDFS||
|yarn|YARN||

## System-wide shell environment configuration
- HADOOP_HOME
- JAVA_HOME

## Configuring Environment of Hadoop Daemons

### etc/hadoop/hadoop-env.sh:

- HDFS_NAMENODE_OPTS
- HDFS_DATANODE_OPTS
- HDFS_SECONDARYNAMENODE_OPTS

### etc/hadoop/mapred-env.sh
- YARN_RESOURCEMANAGER_OPTS
- YARN_NODEMANAGER_OPTS
- YARN_PROXYSERVER_OPTS

### etc/hadoop/yarn-env.sh
- MAPRED_HISTORYSERVER_OPTS

## Configuring the Hadoop Daemons

etc/hadoop/core-site.xml
| Parameter | Value | Notes |
| ------ | ------ |------ |
| fs.defaultFS	 | NameNode URI | |
| io.file.buffer.size	| 131072 |  |

etc/hadoop/hdfs-site.xml
| Parameter | Value | Notes |
| ------ | ------ |------ |
| dfs.namenode.name.dir		 | Path on the local filesystem where the NameNode stores the namespace and transactions logs persistently.| |
| dfs.hosts / dfs.hosts.exclude	| List of permitted/excluded DataNodes. |  |
| dfs.blocksize	| 268435456 ||
| dfs.namenode.handler.count |	100 ||
| dfs.datanode.data.dir | Comma separated list of paths on the local filesystem of a DataNode where it should store its blocks. ||

etc/hadoop/yarn-site.xml
| Parameter | Value | Notes |
| ------ | ------ |------ |
|yarn.acl.enable	|true / false	||
|yarn.admin.acl	|Admin ACL	||
|yarn.log-aggregation-enable	|false||
|yarn.resourcemanager.address	|ResourceManager host:port for clients to submit jobs.	||
|yarn.resourcemanager.scheduler.address	|ResourceManager host:port for ApplicationMasters to talk to Scheduler to obtain resources.	||
|yarn.resourcemanager.resource-tracker.address	|ResourceManager host:port for NodeManagers.	||
|yarn.resourcemanager.admin.address	|ResourceManager host:port for administrative commands.	||
|yarn.resourcemanager.webapp.address	|ResourceManager web-ui host:port.	||
|yarn.resourcemanager.hostname	|ResourceManager host.	||
|yarn.resourcemanager.scheduler.class	|ResourceManager Scheduler class.	||
|yarn.scheduler.minimum-allocation-mb	|Minimum limit of memory to allocate to each container request at the Resource Manager.	||
|yarn.scheduler.maximum-allocation-mb	|Maximum limit of memory to allocate to each container request at the Resource Manager.	||
|yarn.resourcemanager.nodes.include-path / yarn.resourcemanager.nodes.exclude-path|List of permitted/excluded NodeManagers.	||
|yarn.nodemanager.resource.memory-mb	|Resource i.e. available physical memory, in MB, for given NodeManager	||
|yarn.nodemanager.vmem-pmem-ratio	|Maximum ratio by which virtual memory usage of tasks may exceed physical memory	||
|yarn.nodemanager.local-dirs	|Comma-separated list of paths on the local filesystem where intermediate data is written.	||
|yarn.nodemanager.log-dirs	|Comma-separated list of paths on the local filesystem where logs are written.	||
|yarn.nodemanager.log.retain-seconds	|10800||
|yarn.nodemanager.remote-app-log-dir	|/logs	||
|yarn.nodemanager.remote-app-log-dir-suffix	|logs	||
|yarn.nodemanager.aux-services	|mapreduce_shuffle	||
|yarn.nodemanager.env-whitelist	|Environment properties to be inherited by containers from NodeManagers	||
|yarn.log-aggregation.retain-seconds	|-1	||
|yarn.log-aggregation.retain-check-interval-seconds	|-1	||
|yarn.nodemanager.health-checker.script.path	|Node health script	||
|yarn.nodemanager.health-checker.script.opts	|Node health script options		||
|yarn.nodemanager.health-checker.interval-ms	|Node health script interval	||
|yarn.nodemanager.health-checker.script.timeout-ms	|Node health script timeout interval	||

etc/hadoop/mapred-site.xml
| Parameter | Value | Notes |
| ------ | ------ |------ |
|mapreduce.framework.name	|yarn||
|mapreduce.map.memory.mb	|1536||
|mapreduce.map.java.opts	|-Xmx1024M	||
|mapreduce.reduce.memory.mb	|3072||
|mapreduce.reduce.java.opts	|-Xmx2560M	||
|mapreduce.task.io.sort.mb	|512||
|mapreduce.task.io.sort.factor	|100||
|mapreduce.reduce.shuffle.parallelcopies	|50||
|mapreduce.jobhistory.address	|MapReduce JobHistory Server host:port	||
|mapreduce.jobhistory.webapp.address	|MapReduce JobHistory Server Web UI host:port	||
|mapreduce.jobhistory.intermediate-done-dir	|/mr-history/tmp	||
|mapreduce.jobhistory.done-dir	|/mr-history/done	||

## Slave file
- etc/hadoop/workers

## Logging
- etc/hadoop/log4j.properties

## Operating the Hadoop Cluster
### Hadoop Startup
| Node | Script | Notes |
| ------ | ------ |------ |
|hdfs|$HADOOP_HOME/bin/hdfs namenode -format <cluster_name>|First-time only|
|hdfs|$HADOOP_HOME/bin/hdfs --daemon start namenode||
|hdfs|$HADOOP_HOME/bin/hdfs --daemon start datanode||
|hdfs|$HADOOP_HOME/sbin/start-dfs.sh|Operate all nodes in works file via ssh without passphrase|
|yarn|$HADOOP_HOME/bin/yarn --daemon start resourcemanager||
|yarn|$HADOOP_HOME/bin/yarn --daemon start nodemanager||
|yarn|$HADOOP_HOME/bin/yarn --daemon start proxyserver||
|yarn|$HADOOP_HOME/sbin/start-yarn.sh|Operate all nodes in works file via ssh without passphrase|
|mapred|$HADOOP_HOME/bin/mapred --daemon start historyserver||

### Hadoop Shutdown
| Node | Script | Notes |
| ------ | ------ |------ |
|hdfs|$HADOOP_HOME/bin/hdfs --daemon stop namenode||
|hdfs|$HADOOP_HOME/bin/hdfs --daemon stop datanode||
|hdfs|$HADOOP_HOME/sbin/stop-dfs.sh|Operate all nodes in works file via ssh without passphrase|
|yarn|$HADOOP_HOME/bin/yarn --daemon stop resourcemanager||
|yarn|$HADOOP_HOME/bin/yarn --daemon stop nodemanager||
|yarn|$HADOOP_HOME/sbin/stop-yarn.sh|Operate all nodes in works file via ssh without passphrase|
|yarn|$HADOOP_HOME/bin/yarn stop proxyserver||
|mapred|$HADOOP_HOME/bin/mapred --daemon stop historyserver||

## Check Hadoop Services
- /java/bin/jps

## Web Interfaces
| Daemon | Web Interface | Notes |
| ------ | ------ |------ |
|NameNode|http://0.0.0.0:9870|Default HTTP port is 9870.|
|MapReduce JobHistory Server	|http://0.0.0.0:19888/jobhistory|Default HTTP port is 19888.|
|Node Manager|http://0.0.0.0:8043/node||
|ResourceManager|http://0.0.0.0:8088/cluster||
