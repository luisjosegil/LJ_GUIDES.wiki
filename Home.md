Welcome to the LJ_GUIDES wiki!

# AWK
sudo cat /var/log/auth.log | grep "netik_robot" | grep "publickey" | awk -F'[ ]' '{print $1,$2,$3,$4,$17;}'
sudo cat /var/log/syslog | grep "[UFW BLOCK]" |  awk -F'[ ]' '{print $2,$12;}' awk -F'[ ]'

## DOCKER

> Installation

Remove older versions:
sudo apt-get remove docker docker-engine

install the linux-image-extra-* packages for Ubunut 14.04
sudo apt-get install \
    linux-image-extra-$(uname -r) \
    linux-image-extra-virtual

Set up repositories and update:
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

Add Docker’s official GPG key:
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

Verify the key fingerprint
sudo apt-key fingerprint 0EBFCD88

set up the stable repository:
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

Install docker:
sudo apt-get update
sudo apt-get install docker-ce

Test:
sudo docker run hello-world


