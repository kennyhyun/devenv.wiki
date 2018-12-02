## link

### install Docker for windows 10 home edition

Windows 10 Pro is supported by [Docker for Windows](https://docs.docker.com/docker-for-windows/install/)

For home edition

- Install dockerToolBox for Windows
  - [DockerToolBox for Windows](https://docs.docker.com/toolbox/toolbox_install_windows/)


### install Docker for WSL

https://nickjanetakis.com/blog/setting-up-docker-for-windows-and-wsl-to-work-flawlessly
https://blog.jayway.com/2017/04/19/running-docker-on-bash-on-windows/

```
export DOCKER_HOST=tcp://192.168.99.100:2376
export DOCKER_CERT_PATH=/mnt/c/Users/__YOUR_USERNAME__/.docker/machine/certs
export DOCKER_TLS_VERIFY=1
```