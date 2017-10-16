# nmap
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