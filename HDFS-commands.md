### User management

```sh
hdfs dfs -mkdir /user/root
hdfs dfs -chown -R root:root /user/root

hdfs dfs -chmod 0777 /spark-logs

hdfs dfsadmin -refreshUserToGroupsMappings

hdfs dfsadmin -setSpaceQuota 30g /user/root
```