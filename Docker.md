# Docker

## Install Docker

**Source:** https://docs.docker.com/installation/ubuntulinux/

## MongoDB

[tutum-docker-mongodb](https://hub.docker.com/r/tutum/mongodb/)

### Pull Image

```
$ sudo docker pull tutum/mongodb
```

### Create Volume

```
$ sudo mkdir /var/lib/mongodb
```

### Run Image

```
$ sudo docker run -d -p 27017:27017 -p 28017:28017 -v /var/lib/mongodb/:/data/db tutum/mongodb
```

## Install Docker Compose

```
# curl -L https://github.com/docker/compose/releases/download/1.5.0rc2/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
# chmod +x /usr/local/bin/docker-compose
```

Source: https://github.com/docker/compose/releases
