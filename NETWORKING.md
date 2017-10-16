# nmap
Search IPs (with ping)
>nmap -sP 192.168.0.1/24

Search with custom TCP ports
>nmap -sP -PS22 192.168.0.1/24
>nmap -sP -PS22,3389 192.168.0.1/24

Search with UDP ports
>nmap -sP -PU161 192.168.0.1/24

Try with ACK packets
>nmap -sP -PA22 192.168.0.1/24

To be documented:
>nmap -sn 192.168.0.1-254/24 | egrep "scan report" | awk '{print $5}'