# Download mysql
container name: mysql-lj, on port xxxx, with root passwd yyyy
docker run -p xxxx:3306 --name mysql-lj -e MYSQL_ROOT_PASSWORD=yyyy -d mysql/mysql-server:latest
	
# Access to the container
Access to shell
docker exec -it mysql-lj bash

Access to mysql cli
docker exec -it mysql-lj mysql -uroot -p

# Container control
## Stop container
docker stop mysql-lj

## Start container
docker start mysql-lj

## Remove container
docker stop mysql-lj
docker rm mysql-lj

## Default password for shell:

Create file ~/.my.cnf

add:
	[client]
	user=mysqluser
	password=mysqlpass

chmod 0600 ~/.my.cnf

# MYSQL. Commands.
## Add new user for remote access:
CREATE USER 'ljcd'@'localhost' IDENTIFIED BY 'zzzz';
CREATE USER 'ljcd'@'%' IDENTIFIED BY 'zzzz';
GRANT ALL ON *.* TO 'ljcd'@'localhost';
GRANT ALL ON *.* TO 'ljcd'@'%';

# Access to files
GRANT FILE ON *.* TO 'testuser'@'localhost';
mysqldump -u root -p[root_password] [database_name] > dumpfilename.sql
mysql -u root -p[root_password] [database_name] < dumpfilename.sql

# IP Access to mysql
mysql -h 127.0.0.1 --port=xxxx -protocol=TCP -uljcd -p

# Import CSV
mysqlimport -h 127.0.0.1 --port=xxxx -protocol=TCP -uljcd -p data1 $filename
