
## User HOME Directory
On Windows OS, `$HOME` is `C:\Users\<username>`

## NPM

Node Package Manager needs a `package.json` file. Start by running npm init to create one. 

NPM has a number of directories and files for configuration 
    `C:\Users\<username>\AppData\Roaming\npm`
and
    `C:\Users\<username>\.npmrc`
Config info can be viewed via: npm help config

From the directory with the application files run
`C:/Users/<username>/AppData/Roaming/npm/http-server -p8000 -c-1`

Globally versus Locally
$ npm bin
C:\mycode\noendin\github-pages\node_modules\.bin
$ npm bin -g
C:\Users\<username>\AppData\Roaming\npm

By default, `npm install` will install all modules listed as dependencies in package.json.

You can use shortcut -S and -D there -S is --save and -D is '--save-dev. --save (or simple -S): Package will appear in your dependencies. --save-dev (or simple -D): Package will appear in your devDependencies.

## Docker

Under the `$HOME` directory, there is a `.docker` directory.  This contains an ISO image of an OS calle 'Boot2Docker'.  Boot2Docker is a lightweight Linux distribution (based on [Tiny](http://tinycorelinux.net/) Core Linux) to run Docker containers. It runs completely from RAM, is a small ~38MB download and boots in ~5s.  It uses Oracle VirtualBox (VirtualBox is a general-purpose full virtualizer for x86 hardware, targeted at server, desktop and embedded use).  

### Definitions
**Docker (or Dockerized) Hosts** : hosts with Docker Engine on them
**runc** : is a CLI tool for spawning and running containers according to the OCI specification.
**OCI** The Open Container Initiative (OCI)
*gRPC** gRPC a client application can directly call methods on a server application on a different machine as if it was a local object, making it easier for you to create distributed applications and services. 
**docker-containerd** : is the Docker runtime for managing containers. With standalone runtimes like runc, containerd provides a clean integration point for adding runc to the stack as well as managing 100s of containers.This takes container supervision out of the core Docker Engine and into a separate daemon. containerd has full support for starting OCI bundles and managing their lifecycle. This allows users to replace the runc binary on their system with an alternate runtime and get the benefits of still using Docker’s API.  The Docker Engine we will do all the image management stuff as normal but after that the first thing it will do is generate an OCI bundle for the container. This will contain information from the pulled image and runtime information provided via the API. After the configuration has been generated Docker will mount the container’s root filesystem inside the bundle before making the call to containerd to start the container.

###Processes
`root      1353     1  0 11:30 ?        00:00:00 /usr/local/bin/dockerd -D -g /var/lib/docker -H unix:// -H tcp://0.0.0.0:2376 --label provider=virtualbox --tlsv`
`erify --tlscacert=/var/lib/boot2docker/ca.pem --tlscert=/var/lib/boot2docker/server.pem --tlskey=/var/lib/boot2docker/server-key.pem -s aufs`
`root      1363  1353  0 11:30 ?        00:00:00 docker-containerd -l unix:///var/run/docker/libcontainerd/docker-containerd.sock --shim docker-containerd-shim -`
`-metrics-interval=0 --start-timeout 2m --state-dir /var/run/docker/libcontainerd/containerd --runtime docker-runc --debug`


Windows Only
C:\mycode\learn\docker>
C:\mycode\learn\docker>docker-machine ls
NAME      ACTIVE   DRIVER       STATE     URL   SWARM   DOCKER    ERRORS
default   -        virtualbox   Stopped                 Unknown

C:\mycode\learn\docker>docker-machine create localvm --driver virtualbox
Running pre-create checks...
(localvm) Default Boot2Docker ISO is out-of-date, downloading the latest release
...
(localvm) Latest release for github.com/boot2docker/boot2docker is v1.12.5
(localvm) Downloading C:\Users\IBM_ADMIN\.docker\machine\cache\boot2docker.iso from https://github.com/boot2docker/boot2docker/releases/download/v1.12.5/boot2docker.iso...
(localvm) 0%....10%....20%....30%....40%....50%....60%....70%....80%....90%....100%
Creating machine...
(localvm) Copying C:\Users\IBM_ADMIN\.docker\machine\cache\boot2docker.iso to 
C:\Users\IBM_ADMIN\.docker\machine\machines\localvm\boot2docker.iso...
(localvm) Creating VirtualBox VM...
(localvm) Creating SSH key...
(localvm) Starting the VM...
(localvm) Check network to re-create if needed...
(localvm) Waiting for an IP...
Waiting for machine to be running, this may take a few minutes...
Detecting operating system of created instance...
Waiting for SSH to be available...
Detecting the provisioner...
Provisioning with boot2docker...
Copying certs to the local machine directory...
Copying certs to the remote machine...
Setting Docker configuration on the remote daemon...
Checking connection to Docker...
Docker is up and running!
To see how to connect your Docker Client to the Docker Engine running on this virtual machine, run: docker-machine env localvm

C:\mycode\learn\docker>docker-machine env localvm
SET DOCKER_TLS_VERIFY=1
SET DOCKER_HOST=tcp://192.168.99.100:2376
SET DOCKER_CERT_PATH=C:\Users\IBM_ADMIN\.docker\machine\machines\localvm
SET DOCKER_MACHINE_NAME=localvm
REM Run this command to configure your shell:
REM     @FOR /f "tokens=*" %i IN ('docker-machine env localvm') DO @%i

C:\mycode\learn\docker>docker-machine ls
NAME      ACTIVE   DRIVER       STATE     URL                         SWARM   DO
CKER    ERRORS
default   -        virtualbox   Stopped                                       Un
known
localvm   -        virtualbox   Running   tcp://192.168.99.100:2376           v1
.12.5

C:\mycode\learn\docker>@FOR /f "tokens=*" %i IN ('docker-machine env localvm') D
O @%i

C:\mycode\learn\docker>

C:\mycode\learn\docker>set docker
DOCKER_CERT_PATH=C:\Users\IBM_ADMIN\.docker\machine\machines\localvm
DOCKER_HOST=tcp://192.168.99.100:2376
DOCKER_MACHINE_NAME=localvm
DOCKER_TLS_VERIFY=1
DOCKER_TOOLBOX_INSTALL_PATH=C:\Program Files\Docker Toolbox



C:\mycode\learn\docker>docker run -d -p 8000:80 nginx
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
75a822cd7888: Pull complete
0aefb9dc4a57: Pull complete
046e44ee6057: Pull complete
Digest: sha256:fab482910aae9630c93bd24fc6fcecb9f9f792c24a8974f5e46d8ad625ac2357
Status: Downloaded newer image for nginx:latest
73881268c217b6305af6366c60caa16efe7272b194b095778f99b9ba22f2eb1c

C:\mycode\learn\docker>c:\apps\curl.exe 192.168.99.100:8000
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>

C:\mycode\learn\docker>C:\mycode\learn\docker>docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
c04b14da8d14: Pull complete
Digest: sha256:0256e8a36e2070f7bf2d0b0763dbabdd67798512411de4cdcf9431a1feb60fd9
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker Hub account:
 https://hub.docker.com

For more examples and ideas, visit:
 https://docs.docker.com/engine/userguide/


C:\mycode\learn\docker>












