# Download and run docker image
sudo docker pull sath89/oracle-xe-11g

oracle needs 2 TCP ports, 8080 for web interface and 1521 for client connection
sudo docker run --name oracle -d -p 8080:8080 -p 1521:1521 sath89/oracle-xe-11g

To show ports used by oracle container:
docker port oracle

# Remove oracle container
Stop container:
sudo docker stop oracle

Remove container:
sudo docker rm oracle

search image id:
docker images

Remove image:
docker rmi image_id

# Access to oracle shell
sudo docker exec -it oracle bash

sqlpus (user system / passwd oracle ). Passwd must be changed

Create new user OE
>DROP USER OE CASCADE;

CREATE USER OE QUOTA UNLIMITED ON SYSTEM IDENTIFIED BY OE;

Grant CONNECT and RESOURCE roles to the OE user.

>GRANT CONNECT, RESOURCE TO OE;

Create table and fill it with data:
CREATE TABLE OE.WLSLOG(time_stamp VARCHAR2(45) PRIMARY KEY,category VARCHAR2(25),type VARCHAR2(25),servername VARCHAR2(25),code VARCHAR2(25),msg VARCHAR2(45));

INSERT INTO OE.WLSLOG VALUES('Apr-8-2014-7:06:16-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000365','Server state changed to STANDBY');

INSERT INTO OE.WLSLOG VALUES('Apr-8-2014-7:06:17-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000365','Server state changed to STARTING');

INSERT INTO OE.WLSLOG VALUES('Apr-8-2014-7:06:18-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000365','Server state changed to ADMIN');

INSERT INTO OE.WLSLOG VALUES('Apr-8-2014-7:06:19-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000365','Server state changed to RESUMING');

INSERT INTO OE.WLSLOG VALUES('Apr-8-2014-7:06:20-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000331','Started WebLogic AdminServer');

INSERT INTO OE.WLSLOG VALUES('Apr-8-2014-7:06:21-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000365','Server state changed to RUNNING');

INSERT INTO OE.WLSLOG VALUES('Apr-8-2014-7:06:22-PM-PDT','Notice','WebLogicServer','AdminServer','BEA-000360','Server started in RUNNING mode');

[External reference](http://www.toadworld.com/platforms/oracle/w/wiki/11638.using-oracle-database-with-docker-engine)