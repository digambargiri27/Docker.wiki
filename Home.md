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
docker start ngixdocker-machine create -d virtualbox machine2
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
docker exec -it <container ID>   61  docker-machine create -d virtualbox dokcet_test
   62  base=https://github.com/docker/machine/releases/download/v0.16.0 &&   curl -L $base/docker-machine-$(uname -s)-$(uname -m) >/tmp/docker-machine &&   sudo mv /tmp/docker-machine /usr/local/bin/docker-machine &&   chmod +x /usr/local/bin/docker-machine
   63  docker-machine create -d virtualbox docker_test
   64  base=https://github.com/docker/machine/releases/download/v0.16.0
   65  curl -L $base/docker-machine-$(uname -s)-$(uname -m) >/tmp/docker-machine
   66  sudo mv /tmp/docker-machine /usr/local/bin/docker-machine
   67  chmod +x /usr/local/bin/docker-machine
   68  docker-machine create -d virtualbox docker_test
   69  vi ~/.bashrc
   70  vi ~/.bashrc
   71  docker-machine create -d virtualbox docker_test
   72  vi ~/.bashrc
   73  . ~/.bashrc 
   74  docker-machine create -d virtualbox docker_test
   75  docker-machine create -d virtualbox docker-test
   76  docker ps
   77  docker-machine
   78* docker-machine 
   79  docker-machine ls
   80  docker-machine env docker-test
   81  vi ~/.bashrc
   82  ssh 172.20.20.15 2375
   83  ssh admin@172.20.20.150 2375
   84  dockerd
   85  docker-machine ls
   86  history 
[root@pc4 admin]# 
bin/sh OR /bin/bash
apt-get update


docker search apache # search apache 
docker inspect <container ID>
docker start nginxCONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES

docker network ls


base=https://github.com/docker/machine/releases/download/v0.16.0
curl -L $base/docker-machine-$(uname -s)-$(uname -m) >/tmp/docker-machine
sudo mv /tmp/docker-machine /usr/local/bin/docker-machine
chmod +x /usr/local/bin/docker-machine

https://hub.docker.com/_/httpd

https://docs.docker.com/machine/install-machine/

  61  docker-machine create -d virtualbox dokcet_test
   62  base=https://github.com/docker/machine/releases/download/v0.16.0 &&   curl -L $base/docker-machine-$(uname -s)-$(uname -m) >/tmp/docker-machine &&   sudo mv /tmp/docker-machine /usr/local/bin/docker-machine &&   chmod +x /usr/local/bin/docker-machine
   63  docker-machine create -d virtualbox docker_test
   64  base=https://github.com/docker/machine/releases/download/v0.16.0
   65  curl -L $base/docker-machine-$(uname -s)-$(uname -m) >/tmp/docker-machine
   66  sudo mv /tmp/docker-machine /usr/local/bin/docker-machine
   67  chmod +x /usr/local/bin/docker-machine
   68  docker-machine create -d virtualbox docker_test
   69  vi ~/.bashrc
   70  vi ~/.bashrc
   71  docker-machine create -d virtualbox docker_test
   72  vi ~/.bashrc
   73  . ~/.bashrc 
   74  docker-machine create -d virtualbox docker_test
   75  docker-machine create -d virtualbox docker-test
   76  docker ps
   77  docker-machine
   78* docker-machine 
   79  docker-machine ls
   80  docker-machine env docker-test
   81  vi ~/.bashrc
   82  ssh 172.20.20.15 2375
   83  ssh admin@172.20.20.150 2375
   84  dockerd
   85  docker-machine ls
   86  history 
[root@pc4 admin]# 
docker-machine ls
docker-machine create -d virtualbox machine1
docker-machine create -d virtualbox machine2









