# Containerized workspace quickstart
This project provides a simple solution for developing in containerized environment for python development only. There are better ways to do this using devcontainers etc, but this is one way to Rome..

You will connect to the container using ssh after starting the service `ubuntu-dev` in the docker-compose.yml.
exposed port on the host is 2222. 

Assuming;
- you work on linux machine, 
- not behind proxy
- having docker/podman & docker compose installed
- using vscode as IDE

Note;
- only work in ./containers/ubuntu-dev/workspace
- everything will be ignored in ./containers/ubuntu-dev/workspace/project, will be used for your pip installs
- install additional dependancies using dockerfile; install in container as sudo apt-get install xyz will resolve into `E: Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied)`.

## Quick setup in vscode on linux host;
- Add these lines to ~/ssh/config
```
Host dev@localhost:2222
  Hostname localhost
```
- run container using docker-compose
- Connect to container in vscode;
    - new window
    - connect to...
    - connect current window to host...
    - dev@localhost:2222
    - [enter password for dev@localhost] dev
    - open folder...
    - /home/dev/workspace/
    - Done result::: ~/workspace [SSH: localhost:2222]
- next time, when running the container using docker-compose, 
just open recent: `workspace [SSH localhost:2222] ~` 


## Install python deps,opencv as example
- sources: 
    - https://packaging.python.org/en/latest/tutorials/installing-packages/
    - https://pypi.org/project/opencv-python/
- In development container, open terminal and enter;
```shell
python3 -m venv ~/workspace/project/dev
source ~/workspace/project/dev/bin/activates
pip install opencv-python
```

## Used Prompts
### Dockerfile:
```
create ubuntu image with ssh access having git,python and curl installed
```
```
make dir workspace for the dev user and make it owner
```
### docker-compose.yml
```
add service named devcontainer which build the image from local dockerfile in containers/ubuntu-dev/config
```