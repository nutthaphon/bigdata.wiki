## Update images from a running container

### Stop running container 
```sh
cd ~/Docker/bigdata
docker-compose -f docker-compose-cluster.yml stop hdmaster
docker-compose -f docker-compose-cluster.yml stop hdslave1
docker-compose -f docker-compose-cluster.yml stop hdslave2
docker-compose -f docker-compose-cluster.yml stop hiveserver2
docker-compose -f docker-compose-cluster.yml stop nifiserver
docker-compose -f docker-compose-cluster.yml stop zeppelin
docker-compose -f docker-compose-cluster.yml stop mongodb
docker-compose -f docker-compose-cluster.yml stop columnstore
docker-compose -f docker-compose-cluster.yml stop mysql
docker-compose -f docker-compose-cluster.yml stop hueserver
```

### To commit container
```sh
docker commit hdmaster nutthaphon/hadoop-master:3.1.2-spark2.4.3-jdk8
docker commit hdslave1 nutthaphon/hadoop-slave1:3.1.2-spark2.4.3-jdk8
docker commit hdslave2 nutthaphon/hadoop-slave2:3.1.2-spark2.4.3-jdk8
docker commit hiveserver2 nutthaphon/hive2:3.1.1-jdk8
docker commit nifiserver nutthaphon/nifi:1.9.2-jdk8
docker commit zeppelin nutthaphon/zeppelin:0.8.1-sshd
docker commit mongodb nutthaphon/mongo:4.0.10
docker commit columnstore nutthaphon/mariadb-columnstore:1.2.3
docker commit mysql nutthaphon/mariadb:10.4.6
docker commit hueserver nutthaphon/hue:4.4.0
```
### To delete a containers
```sh
cd ~/Docker/bigdata
docker-compose -f docker-compose-cluster.yml rm -f hdmaster
docker-compose -f docker-compose-cluster.yml rm -f hdslave1
docker-compose -f docker-compose-cluster.yml rm -f hdslave2
docker-compose -f docker-compose-cluster.yml rm -f hiveserver2
docker-compose -f docker-compose-cluster.yml rm -f nifiserver
docker-compose -f docker-compose-cluster.yml rm -f zeppelin
docker-compose -f docker-compose-cluster.yml rm -f mongodb
docker-compose -f docker-compose-cluster.yml rm -f columnstore
docker-compose -f docker-compose-cluster.yml rm -f mysql
docker-compose -f docker-compose-cluster.yml rm -f hueserver
```
### To start and re-create a containers
```sh
cd ~/Docker/bigdata
docker-compose -f docker-compose-cluster.yml up -d hdmaster
docker-compose -f docker-compose-cluster.yml up -d hdslave1
docker-compose -f docker-compose-cluster.yml up -d hdslave2
docker-compose -f docker-compose-cluster.yml up -d hiveserver2
docker-compose -f docker-compose-cluster.yml up -d nifiserver
docker-compose -f docker-compose-cluster.yml up -d zeppelin
docker-compose -f docker-compose-cluster.yml up -d mongodb
docker-compose -f docker-compose-cluster.yml up -d columnstore
docker-compose -f docker-compose-cluster.yml up -d mysql
docker-compose -f docker-compose-cluster.yml up -d hueserver
```

### Do for all, please use with an attention
### Stop and delete containers and its volumes for all services
```sh
cd ~/Docker/bigdata
docker-compose -f docker-compose-cluster.yml down

```
****Ensure all images are updated by docker commit
### Create and start a new container and its volumes for all services
```sh
cd ~/Docker/bigdata
docker-compose -f docker-compose-cluster.yml up

```
