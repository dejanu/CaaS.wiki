Docker Issues

- https://phoenixnap.com/kb/cannot-connect-to-the-docker-daemon-error

- docker private ing registry
x509 certificate signed by unknown authorithy

#add insecure registries
/etc/docker/daemon.json
```json

{
  "insecure-registries" : [" open.docker.ing.net"]
}
```
--------------------------

-  Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running? =>
===>Unit docker.socket not found (even if systemctl restart docker)
USING systemd to control docker daemon
```bash
$ systemctl status docker
$ journalctl -xe



#modify
$ systemctl edit docker.service
(Modifies /etc/systemd/system/docker.service)

#reload unit files
$ systemctl edit docker.service
$ service docker start

#restart docker daemon
$ systemctl daemon-reload
```
------------------------
GET Docker Metrics for Prometheus
The command below will update the systemd configuration used to start Docker to set the flags when the daemon starts and then restarts Docker.

```bash
echo '{ "metrics-addr" : "127.0.0.1:9323", "experimental" : true }' > /etc/docker/daemon.json
systemctl restart docker
```
--------------------------DIGEST
sha256 digest  while Tags are mutable digest aren't and prevent race condition
```bash
#view how an image was build
docker history imageID

#list images together with digest
docker images --digest

#pull using digest
docker pull open.docker.ing.net/cbportal-xsso@sha256:8e8a202aeed0408154b09bb7b8b10d6aee4c13e5ca265d12c7c158d0d2e9d118

docker tag imageID repository/image:TAG
docker tag cc4d6f56c580 open.docker.ing.net/cbportal-xsso:stable

docker tag cc4d6f56c580 open.docker.ing.net/cbportal-xsso:stable
docker push open.docker.ing.net/cbportal-xsso:stable

docker cp CONTAINER:SRC_PATH DEST_PATH|-

```

-------------------------------------------------

Grafana 
7ff86009216f: Layer already exists 
6b88ef0ab929: Layer already exists 
4d3a61a905dd: Layer already exists 
4275b219d6f8: Layer already exists 
39b8a2f30b6a: Layer already exists 
5dacd731af1b: Layer already exists 
latest: digest: sha256:fccbbbd61b3e961af2dddf2f182fa5c4eab75905ce10fa597c4037f19772b4cd size: 1576

Prometheus

us81jt@devtop:~/Playground/monitoringz$ docker push open.docker.ing.net/prometheus
The push refers to repository [open.docker.ing.net/prometheus]
f7173dd42f0e: Layer already exists 
ac8335baf478: Layer already exists 
35b9ba125583: Layer already exists 
003d5cf53b05: Layer already exists 
f3ef9e83fdbb: Layer already exists 
e9801bf74276: Layer already exists 
c2a287dba13b: Layer already exists 
986894c42222: Layer already exists 
adab5d09ba79: Layer already exists 
latest: digest: sha256:7ebbdf175da46fa346ba1e24cf0299bf47c31d199ffc276df1c68ed323606c31 size: 2198
us81jt@devtop:~/Playground/monitoringz$ 

-------------- Docker retag/rename image--------

docker tag server:latest myname/server:latest

