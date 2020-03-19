Follow below steps for installing Docker-CE (Community Edition) on CentOS 7 OS.

> sudo yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine

> sudo yum install -y yum-utils device-mapper-persistent-data lvm2

> sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

> sudo yum install -y docker-ce docker-ce-cli containerd.io

> sudo systemctl start docker

> sudo systemctl enable docker

> docker --version

> sudo docker run hello-world

The last command, if run successfully will confirm that Docker is correctly installed on your system or not.