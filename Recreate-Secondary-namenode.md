
```sh
hdfs dfsadmin -safemode enter
```
to confirm and ensure it is in safemode
```sh
hdfs dfsadmin -safemode get 
```
```sh
hdfs dfsadmin -saveNamespace
hdfs dfsadmin -safemode leave

hdfs --daemon stop secondarynamenode

hdfs getconf -confKey dfs.namenode.checkpoint.dir
mv /home/hadoop/tmp/dfs/namesecondary /home/hadoop/tmp/dfs/namesecondary.old

hdfs secondarynamenode -checkpoint force
hdfs --daemon start secondarynamenode

```