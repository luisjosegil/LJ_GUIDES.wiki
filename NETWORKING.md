## IP Scan (paralell)
#!/bin/sh
echo $(seq 254) | xargs -P255 -I% -d" " ping -W 1 -c 1 192.168.0.% | grep -E "[0-1].*?:"


## nmap
Search IPs (with ping)
>nmap -sP 192.168.0.1/24
>nmap -sn 192.168.0.1-254/24 | egrep "scan report" | awk '{print $5}'

Search with custom TCP ports
>nmap -sP -PS22 192.168.0.1/24
>nmap -sP -PS22,3389 192.168.0.1/24

Search with UDP ports
>nmap -sP -PU161 192.168.0.1/24

Try with ACK packets
>nmap -sP -PA22 192.168.0.1/24

Not documented (yet):
>for i in $(seq 0 200000); do nc -v -n -z -w 1 87.222.41.166 $i 2>&1; done | grep 'succeeded'

Forward ports
>netcat -L 127.0.0.1:22 -p 8080 -vvv
>Listen on port 8080 of the server, and when somebody tries to connect, establish a link with 127.0.0.1:22

## nc
>for i in $(seq 1 201); do for j in 22 80 8080 3386; do nc -v -n -z -w 1 192.168.0.$i $j 2>&1; done; done | grep 'succeeded'
>for i in $(seq 21 50000); do nc -v -n -z -w 1 87.222.15.127 $i 2>&1; done | grep 'succeeded'

## Open ports in our own machine
>sudo netstat -plnt

## UFW
sudo ufw allow 1000:2000/tcp

sudo ufw allow from 192.168.255.255

sudo ufw delete allow ssh

sudo ufw enable

sudo ufw status

## SSH
4K RSA Key
>ssh-keygen -t rsa -b 4096 -C "user__machine_name"

2K RSA Key
>ssh-keygen -t rsa -C "user__machine_name"


REVERSE SSH:

Remote machine generates SSH conn and opens a port in the server side:

To open a remote SSH conn on remote side:
>ssh -p10022 -R 20152:localhost:22 user@server

and on server side:
>ssh -p20152 netik_robot@localhost


