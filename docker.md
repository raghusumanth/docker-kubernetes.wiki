Welcome to the docker-kubernetes wiki!

What is Docker?
It is a platform or ecosystem around creating and running containers.
Docker ecosystem: Docker client, Docker server, Docker Machine, Docker Images, Docker Hub, Docker Compose. 

Container: Instance of an image runs a program. It is a program with its own isolated set of hardware resources(memory, networking technology, harddrive space etc).

Image: Single file with all the deps and configs required to run a program.

Why use Docker?
makes it easy to install/run a software on any given computer/webservers/cloud computing platforms without worrying about setup or dependencies. 


Docker for Windows/Mac:(Docker Client, Docker Server)
Docker Client(Docker CLI): tools that we are going to issue commands to docker server.

Docker Server(Docker Daemon): Tool that is responsible for creating images, running containers, maintaining containers, uploading images etc.


docker.com for installing docker software.



after installation check the docker version installed by executing:

docker version

In order to push and pull images, you will need to login to the Dockerhub. In your terminal, run docker login and then enter your Dockerhub account's username and password.

docker run hello-world


Testing Docker Compose:
docker-compose -v
This should print the version and build numbers to your console.

docker run hello-world

docker server checks for the image is locally or not in image cache. initially image cache will be empty. As the image is not available docker server will decide to reachout to free image repository called Docker Hub. docker image will be pulled from it and places the image in imagecache and runs a container/program out of it. if we try to run same image it will not be pulled/downloaded from docker hub instead the image present in image cache will be reused as it is not the first time.

what exactly is a container and how it is running on your machine:

Quick overview of OS:

Chrome/Terminal/NodeJS (processes running on computer)
System calls(Running program issues request to kernel to interact with a piece of hardware): these are like function invocations.
Kernel(Governs access between programs and actual harddrive)
CPU/Memory/HardDisk


The entire process of segmenting a hardware resource based on process asking for it is called namespacing. we can do namespacing for softwares as well. 
(Processes, Harddrive, network, Users, Hostnames, Interprocess Communication)


Control Groups(cgroups): used to limit amout of resources used per process.(Memory, CPU Usage, HD I/O, Network Bandwith).


Using these features we can really isolate a single process. we can amount of resources/bandwith a process can talk to. 


A Container is a process or set of processes that have a grouping of resources specifically assigned to it. 




Image is a FS snapshot like set of predefined directories and startup commands.

image will be taken and eventually turned to a container.
these namesspaces and controlgroup are available in linux not on windows/mac.


docker run <imagename>
ex: docker run hello-world

overriding default commands:
docker run <imagename> command!(Default command will be overridden)
docker run busybox echo hi there
docker run busybox ls

FS snapshot: bin, dev,etc,home,proc,root

docker run hello-world echo hi there
docker run hello-world ls

listing running containers:
docker ps

listing all containers including stopped containers:
docker ps -a
docker ps --all

container lifecycle:

docker run= docker create + docker start

docker create is to create a container out of an image.


docker create hello-world //creates container with create command
docker start -a <container id>
docker start <containerId>

-a makes the docker to watch for output from the container and print on the terminal.

docker system prune

docker logs <container id>
docker create busybox echo hi there
docker start <containerid>
docker logs <containerid>   // to get emitted logs from the container

docker stop <containerid> //graceful termination
docker kill <containerid> //immediate termination
docker create busybox ping google.com
docker start <containerid>
with stop command docker container doesn't stop in 10 seconds..it execute docker kill command.















