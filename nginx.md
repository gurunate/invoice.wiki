# nginx #

https://hub.docker.com/_/nginx/

## Setup ##

```
$ docker pull nginx
```

## Run ##

```
$ docker run --name some-nginx -v /some/content:/usr/share/nginx/html:ro -d nginx
```