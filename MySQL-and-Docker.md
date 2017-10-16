# Download mysql
container name: mysql-lj, on port xxxx, with root passwd yyyy
docker run -p xxxx:3306 --name mysql-lj -e MYSQL_ROOT_PASSWORD=yyyy -d mysql/mysql-server:latest
	
## Access to the container
Access to shell
docker exec -it mysql-lj bash

Access to mysql cli
docker exec -it mysql-lj mysql -uroot -p

### Container control
Stop container
docker stop mysql-lj

Start container
docker start mysql-lj

Remove container
docker stop mysql-lj
docker rm mysql-lj


#### MYSQL. Add new user for remote access:
CREATE USER 'ljcd'@'localhost' IDENTIFIED BY '000000';
CREATE USER 'ljcd'@'%' IDENTIFIED BY '000000';
GRANT ALL ON *.* TO 'ljcd'@'localhost';
GRANT ALL ON *.* TO 'ljcd'@'%';


##### IP Access to mysql
mysql -h 127.0.0.1 --port=33060 -protocol=TCP -uljcd -p

###### Import CSV
mysqlimport -h 127.0.0.1 --port=33060 -protocol=TCP -uljcd -p data1 $filename
