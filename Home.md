# Install Docker
sudo curl -fsSL http://get.docker.com -o - | bashtime && dokcer run -t -p 

sudo systemctl enable --now docker
newgrp docker
sudo systemctl enable --now docker
docker run busybox
#Run the ngix in docker
docker run -it nginx:latest -p 80:80
docker run -it -p 80:80 --name nginx nginx:latest
dokcer run -d -p 80:80 --name nginx nginx:latest
docker ps -atime && dokcer run -t -p 

docker ps -a | awk 'NR>1 {print $1}'
docker start ngix
docker stop nginx---------------------------------------------------------------------
docker rm -f $(docker ps -a | awk 'NR>1 {print $1}')
apt-get 
docker network ls
dokcer stop nginxtime && dokcer run -t -p 

docker ps -a
docker rm -f $(docker ps -a | awk'NR>1 {print $1}')
docker image prune -af # delete all the images fromt he docker.

------------------------
docker info
---------------------------
docker image prune
docker run -it -p 80:80 --name ngix nginx:latest
docker exec -it <container ID> bin/sh OR /bin/bash
apt-get update


docker search apache # search apache 
docker inspect <container ID>
docker start nginx
docker network ls






