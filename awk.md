>sudo cat /var/log/auth.log | grep "netik_robot" | grep "publickey" | awk -F'[ ]' '{print $1,$2,$3,$4,$17;}'
>sudo cat /var/log/syslog | grep "[UFW BLOCK]" |  awk -F'[ ]' '{print $2,$12;}' awk -F'[ ]'
