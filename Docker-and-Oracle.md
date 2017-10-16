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

> Create new user OE
DROP USER OE CASCADE;

CREATE USER OE QUOTA UNLIMITED ON SYSTEM IDENTIFIED BY OE;

> Grant CONNECT and RESOURCE roles to the OE user.

GRANT CONNECT, RESOURCE TO OE;



