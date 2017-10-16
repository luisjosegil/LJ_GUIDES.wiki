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

> Install and remove dockerfile

docker build -t friendlyname .  # Create image using this directory's Dockerfile
docker run -p 4000:80 friendlyname  # Run "friendlyname" mapping port 4000 to 80
docker run -d -p 4000:80 friendlyname         # Same thing, but in detached mode
docker ps                                 # See a list of all running containers
docker stop <hash>                     # Gracefully stop the specified container
docker ps -a           # See a list of all containers, even the ones not running
docker kill <hash>                   # Force shutdown of the specified container
docker rm <hash>              # Remove the specified container from this machine
docker rm $(docker ps -a -q)           # Remove all containers from this machine
docker images -a                               # Show all images on this machine
docker rmi <imagename>            # Remove the specified image from this machine
docker rmi $(docker images -q)             # Remove all images from this machine
docker login             # Log in this CLI session using your Docker credentials
docker tag <image> username/repository:tag  # Tag <image> for upload to registry
docker push username/repository:tag            # Upload tagged image to registry
docker run username/repository:tag




