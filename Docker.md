## Containers


* Linux Namespaces = Kernel can place specific system resources inside a namespace and ensures that processes that are members of that namespace can see resources like : _files, Process Id list, network interfaces, mount points, hostname__ Each container is added to a specific set of namespaces, which are only used by that container.

* Linux Control Groups (cgroups) = limits the amount of resources the process can consume (CPU, memory). Control groups partition sets of processes and their children into groups in order to manage and limit the resources they consume. Control groups place restrictions on the amount of system resources the processes belonging to a specific container might use. This keeps one container from using too many resources on the container host.

* Union Filesystem (UFS) = union filesystem which allows multiple filesystems to be overlaid and to be presented as a single filesystem.

* SELinux = mandatory access control system that is used to protect containers from each other and to protect the container host from its own running containers. Standard SELinux type enforcement is used to protect the host system from running containers. Container processes run as a confined SELinux type that has limited access to host system resources. In addition, sVirt uses SELinux Multi-Category Security (MCS) to protect containers from each other. Each container's processes are placed in a unique category to isolate them from each other.   
* Container runtime = SW that manage images and executes containers on a node (e.g: runC, containerd - used by docker, rkt, CRI-O)

*LXC* (LinuX Containers) = is a SW virtualization at OS system-level method for running multiple isolated Linux containers.  
*LXD* (system daemon written in GO) provides a REST-like CLI for user to control LXC containers. LXD needs LXC
***

* Container = segregated user-space environments for running applications isolated from other applications sharing the same host OS
* Image = read-only templates that contain a runtime environment that includes application libraries and applications  
* **The container it's using its own PID Linux namespace and has a completely isolated process tree from the host os and his own filesystem**   
`ps aux` from host shows only the container process and 'ps aux' from container show all the processes running inside the container, if you want to see the processes running inside the container:`docker container top CONTAINER [ps OPTIONS]`

* Docker registry and repos:
```bash
  - An image is a combination of a JSON manifest and individual layer files
  - Images are stored in collections, known as a repository
  - A registry instance may contain several repositories
  - A registry is a storage and content delivery system, holding named Docker images, available in different tagged versions. 
``` 
  - E.g.: [DockerHub](https://hub.docker.com/) is a hosted Registry. Documentation concerning deploying a registry [here](https://docs.docker.com/registry/deploying/)

## Architecture

![docker daemon](https://qph.fs.quoracdn.net/main-qimg-87fa823db9f7a121c09951d314a9995d)  

* Docker engine = client application that builds and executes containers using Docker components
* REST API communication mean between Docker engine and Docker Daemon
* Docker Daemon = server which listens for REST API requests coming from Docker engine and then interacts with the OS, you can used `dockerd` command to start and manipulate docker daemon.   

**Dockerd** is the persistent process that manages containers. Docker uses different binaries for the daemon and client. To run the daemon you type dockerd.    

The Docker daemon can listen for Docker Engine API requests via three different types of Socket: unix, tcp, and fd. 

In a Red Hat Enterprise Linux environment, the daemon is represented by a **systemd unit** called **docker.service**

* **So dockerd is a server, as a daemon**   
`sudo usermod -a -G docker $USER`

* The default configuration file for the docker daemon is located in `/lib/systemd/system/docker.service`, while custom configuration can be placed in `/etc/systemd/system/docker.service` or in `/etc/systemd/system/docker.service.d/` folder, 
which overrides the default.

https://github.com/moby/moby/blob/master/contrib/init/systemd/docker.service

### Commands

* docker pull IMAGE:TAG
```bash
# docker pull dejanualex/pythonwebapp:part2
```

* docker run IMAGE:TAG (pull and run image)   
  * pull image and open bash inside container
```# docker run --name test -it IMAGE bash```  

  * pull image and attach tty and run in bacground
```# docker run -name alpine1 -dit alpine ash```

  * go in the container
```# docker attach alpine1```
  * detach from container without stopping it: **CTR+pq**

  * pull image and overwrite entry-point
```#docker run -it --entrypoint /bin/bash IMAGE```  
  * pull image and inject environment variable
```#docker run -e "SPRING_PROFILES_ACTIVE=dev" -e "ibs.redirectUri=www.example.com"  IMAGE```  
  * pull image and run the container in background 
```#docker run --detach --name jan --publish 127.0.0.1:6379:6379 redis```

* docker start CONTAINER (start a stopped container)
```# docker start -ai CONTAINER```   

-a = attach to STDIN, STDOUT and/or STDERR

-t = allocate a pseudo-tty

-d = detach 

-w = specify working directory 

-i = keep STDIN open even if not attached   
-p = publish first one is the HOST port, and the second is the CONTAINER port.

* docker exec CONTAINER command (run a command in a running container) always go for root
```bash
#docker exec -itu 0 container_name /bin/sh 
#docker exec -id container_name /bin/bash
#docker exec -d -w /temp ubuntu_bash touch my_file.sh
#docker exec CONTAINER cat /etc/hostname (/bin/echo 'Hello world')
```

1. **Bind-mount** vs **volume**

* Bind-mount = file/dir from host referenced by full path on host machine, bind-mount can be modified by any process besides Docker. The advantage is that the if the file/dir doesn't exist on host, docker engine will create it on the host.

```bash
# docker run -p 80:8080 -v /opt/jenkins_data:/var/jenkins_home jenkins
# docker run -p 80:8080 -v $PWD:/var/jenkins_home jenkins
# docker run --mount type=bind,source=/opt/jenkins_data,target=/var/jenkins_home jenkins
```
```bash
$ docker run -d \
  -it \
  --name devtest \
  --mount type=bind,source="$(pwd)"/target,target=/app \
  nginx:latest
```

* Volume = the host filesystem also stores volumes, but the difference is that Docker completely manages them and stores them in docker's storage directory on host machine

```bash
# docker run --mount type=volume,source=/opt/jenkins_data,target=/var/jenkins_home jenkins
```


- On MAC docker runs inside `xhyve` virtual machine, so /var/lib/docker/volumes don’t even exist on the host, you can use the magic screen command to get a shell in the VM if you need to access your mounted volume, you create a container that is mounted to the volume you need, basically share volume between containers"
```bash
# docker run --name eminesu -v test:/test -it alpine /bin/sh
# docker run --name blaga -v test:/test -it alpine /bin/sh
```

2. **Copy-Contents to/from container**

Copy a file from host to container:  

`$ docker cp foo.txt 72ca2488b353:/foo.txt` . 

Copy a file from Docker container to host:
`$ docker cp 72ca2488b353:/foo.txt foo.txt`
### Docker Hub (registry):  

- public/private service for hosting docker repositories aka registry
- registry = collection of repositories
- repository = collection of different image versions (versioned by tags)
- image = sort-of git repo 
Images are stored in collections, known as a repository
- Docker Hub allows to push image if image repository name == Docker Hub ID  
```bash
# docker build -t username/image_name:tag_name .
# docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG] 
$ docker tag dejanualex/kubia
```
### Remove Docker

- ubuntu
```bash
sudo apt-get purge docker-ce
sudo rm -rf /var/lib/docker
sudo rm -rf /etc/docker
sudo apt-get purge -y docker-engine docker docker.io docker-ce  
sudo apt-get remove docker docker-engine docker.io containerd runc
```
- Stop/Remove containers
```bash
//stop all container using their ids
#docker stop $(docker ps -q) 
//remove all stopped containers 
#docker rm -f $(docker ps -aq -f  status=exited) 
```

### Docker machine and Docker compose

* Docker machine =  tool that lets you install Docker Engine on Virtual Hosts and then manage the hosts using `docker-machine` commands, you can use Machine to create Docker hosts 
* Docker compose = tool for running multi-container dockerized applications, you can use YAML file to configure and define  your application services. Docker compose can be installed via `pip install docker-compose`. Docker 
```bash
# verify docker-compose.yml
$ docker-compose config 
$ docker-compose -f ~/absolute/file_path
$ docker-compose up
$ docker-compose down
$ docker-compose ps
# scale a certain service to a number of instances
$ docker-compose -d scale service_name=4
```

**CleaUP**
```
#stop all containers using their id
$ docker stop $(docker ps -q)  

# remove all stopped containers
$ docker rm -f $(docker ps -aq -f  status=exited) 

# remove all images
docker rmi -f $(docker images -aq)
```


***

### [Networking](https://docs.docker.com/network/) 

## Default bridge network (private internal network)

- By default containers connect to the default **bridge network**, whose gateway is 172.17.0.1
- `ifconfig` sees it as **docker0**

`$ docker network ls`  
```
NETWORK ID          NAME                DRIVER              SCOPE
17e324f45964        bridge              bridge              local
6ed54d316334        host                host                takes out any isolation between container and host
7092879f2cc8        none                null                local
```
- create 2 containers:
```
#ash=alpine shell dit=detach interactive terminal
$docker run -dit --name alpine1 alpine ash   
$docker run -dit --name alpine2 alpine ash
```  

`$ docker network inspect bridge` will give us the output
```
    {
        "Name": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.17.0.0/16",
                    "Gateway": "172.17.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Containers": {
            "602dbf1edc81813304b6cf0a647e65333dc6fe6ee6ed572dc0f686a3307c6a2c": {
                "Name": "alpine2",
                "EndpointID": "03b6aafb7ca4d7e531e292901b43719c0e34cc7eef565b38a6bf84acf50f38cd",
                "MacAddress": "02:42:ac:11:00:03",
                "IPv4Address": "172.17.0.3/16",
                "IPv6Address": ""
            },
            "da33b7aa74b0bf3bda3ebd502d404320ca112a268aafe05b4851d1e3312ed168": {
                "Name": "alpine1",
                "EndpointID": "46c044a645d6afc42ddd7857d19e9dcfb89ad790afb5c239a35ac0af5e8a5bc5",
                "MacAddress": "02:42:ac:11:00:02",
                "IPv4Address": "172.17.0.2/16",
                "IPv6Address": ""
            }
        },
```

-Check ping from alpine1 to alpine2:
`$ docker container attach alpine1` and from container `# ping 127.17.0.3` will work .  

## User defined bridge network  

- Create network: `$ docker network create --driver bridge alpine-net`  
- Attach containers to it: 
```
$ docker run -dit --name alpine1 --network alpine-net alpine ash
$ docker run -dit --name alpine2 --network alpine-net alpine ash
```
- Due to service discovery enabled by [embedded DNS server](https://docs.docker.com/v17.09/engine/userguide/networking/configure-dns/), it is possible to `#ping alpine2` from alpine1 container.

## Overlay network (distributed network among multiple Docker daemon hosts spanning on multiple nodes)

- Create network `$ docker network create --driver overlay --subnet 10.0.9.0/24 my-overlay-network`  
- Attach container `$ docker service create --replicas 2 --network my-overlay-network nginx`


## Inspect docker image

`$ docker history <image_name>` vs `$ dive` tool https://github.com/wagoodman/dive

## Build Docker from sources


https://oyvindsk.com/writing/docker-build-from-source

```bash
# build-essential package for gcc and make
sudo apt update && sudo apt upgrade
apt-get install build-essential

# clone git
apt install git
git clone https://github.com/docker/docker.git

# install docker
 curl -fsSL https://get.docker.com -o get-docker.sh
 sudo sh get-docker.sh

# install go
wget -c https://dl.google.com/go/go1.14.2.linux-amd64.tar.gz -O - | sudo tar -xz -C /usr/local


# install dependecies
apt install pkg-config
apt-get install libdevmapper-dev
apt install libpcap-dev


# build targets
sudo make install

# create 10 containers
for i in {1..10}; do docker run -d alpine ping dejanu.github.io; done

# get names
docker ps --format '{{ .Names }}'

#stop all containers using their id
$ docker stop $(docker ps -q)  

# remove all stopped containers
$ docker rm -f $(docker ps -aq -f  status=exited)

# remove unused images
docker image prune -a
```

* Links:

https://docs.docker.com/glossary/

https://kodekloud.com/blog/kubernetes-removed-docker-what-happens-now/

https://kodekloud.com/blog/docker-vs-containerd/

https://www.docker.com/blog/demystifying-open-container-initiative-oci-specifications/

https://developers.redhat.com/blog/2018/02/22/container-terminology-practical-introduction#containers_101

https://www.techtarget.com/searchitoperations/tip/A-breakdown-of-container-runtimes-for-Kubernetes-and-Docke

