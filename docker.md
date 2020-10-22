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
* docker run <imagename> command!(Default command will be overridden)
* docker run busybox echo hi there
* docker run busybox ls

FS snapshot: bin, dev,etc,home,proc,root

* docker run hello-world echo hi there
* docker run hello-world ls

listing running containers:
docker ps

listing all containers including stopped containers:
* docker ps -a
* docker ps --all

* container lifecycle:

* docker run= docker create + docker start

* docker create is to create a container out of an image.


* docker create hello-world //creates container with create command
* docker start -a <container id>
* docker start <containerId>

* -a makes the docker to watch for output from the container and print on the terminal.

* docker system prune
removing stopped containers:
docker system prune
- all stopped containers
- all networks not used by at least one container
- all dangling images
- all dangling build cache



to start docker:
docker start <container id>



Retrieving Log Outputs:

Stopping Containers:

MultiCommand Containers


* docker logs <container id>
* docker create busybox echo hi there
* docker start <containerid>
* docker logs <containerid>   // to get emitted logs from the container

* docker stop <containerid> //graceful termination
* docker kill <containerid> //immediate termination
* docker create busybox ping google.com
* docker start <containerid>
with stop command docker container doesn't stop in 10 seconds..it execute docker kill command.

executing commands in a running container:
docker exec -it <containerid> <command>

docker: reference to docker client
exec: run another command
-it: allow us to provide input to the container
<command>: command to execute
docker exec -it <containerid> redis-cli

docker exec -it <containerid> bash

* purpose of -it
* every single container is running inside a virtual machine running linux.
* these processes run on a linux eventhough docker is running on windows/mac.
* every process running in a container has 3 communication channels attached to it.
* STDIN, STDOUT, STDERR

These channels are used to communicate information either into the process or out from the process. 
-it= -i -t

Getting command prompt in a container:
docker exec -it <containerid> sh
//gets full access inside the container
command processors: 
bash
powershell
zsh
sh

docker run -it <imagename> <command>
docker run -it busybox sh


container isolation:
ctrl+c
ctrl+d
exit

Two containers will not automatically share their filesystem.


Building Custom Images through Docker Server-
Creating Docker Images:
Each docker image has a FSSnapshot and Startup Command

Dockerfile(Configuration to define how our container should behave)
Docker Client(Docker Cli provides docker file to the server)
Docker Server(Looks at all the lines of docker file configuration and builds a usable image to startup a new container)
Unsable Image


Creating a Docker File Flow:
* ->Specify a base image
* ->Run some commands to install additional programs
* ->Specify a command to run on container startup


#Use an existing image as a base
FROM alpine

#Download and install a dependency
RUN apk add --update redis

#Tell the image what to do when it starts as a container
CMD  ["redis-server"]


to build the image from a docke rfile:
docker build .
docker run <imageid>

Dockerfile  Teardown
Writing a dockerfile==Being given a computer with no OS and being told to install Chrom

what is baseimage?
* it is the initial OS from where we build the image
* base image is decided based on the need
* they come with a preinstalled set of programs that are useful to you
* apk: apache package manager

The build process in detail:
during RUN command a temporary inmemory container is created to execute the RUN commands.


when certain parts of the image building are used again then the docker will try to fetch the image generated from cache instead of execute those steps again.
if series of steps are going to change then it is going to build the steps again instead of taking from cache


Tagging an image:
* docker run <imageid/tag>

* docker build -t <tagname> <specify the directory of files/folders to use for the build>
* docker build -t <tagname> .
* <tagname>=<dockerid>/<repo/projectname>:<latest/version> 

generating image with docker commit:
We can also use a container to generate image out of it. Use an existing image to create a container. The container can be modified and an image can be generated from it.

* docker run -it alpine sh
* apk add --update redis
* docker commit -C 'CMD "redis-server"' <id of running container>

* docker run <imageid>

Making real project with Docker:

Steps:

* create nodejs webapp
* create a dockerfile
* build image from dockerfile
* run image as container
* connect to webapp from a browser

NodeJS:

package.json:
{
"dependencies":{
"express":"*"
},
"scripts":{
"start":"node index.js"
}
}

index.js:
const express=require('express');

const app=express();
app.get('/',(req,res)=>{

res.send('Hello NodeJS');

});

app.listen(8080,()=>{
console.log('Listening on port: 8080');
});



Dockerfile

FROM alpine
RUN npm install
CMD ["npm","start"]


Gets error saying npm is not available

hub.docker.com

#Using different image
FROM node:6.14
RUN npm install 
CMD ["npm","start"]


FROM node:alpine
COPY ./ ./
RUN npm install
CMD ["npm","start"]


make sure index.js and package.json files is available inside the container when we run npm install command.


using Docker Toolbox that we will not be able to use localhost in any of the applications going forward. Instead, we will need to use the IP address returned by running docker-machine ip

Very commonly this is 192.168.99.100, but for you, it could be slightly different.



Copying Build files:

COPY <PATH TO FOLDER TO COPY FROM ON YOUR MACHINE RELATIVE TO BUILD CONTEXT> <PLACE TO COPY STUFF TO INSIDE THE CONTAINER>

COPY ./ ./

docker build -t raghu/simpleweb .

docker run raghu/simpleweb


by default no traffic that is coming to the computer/localhost network will not be routed to the container. container will have isolated set of ports that can receive traffic. By default no incoming traffic into the computer is going to be directed into the container. into to redirect the localhost requests we have to setup explicit port mapping. with this automatically the requests are redirected to the container ports. this is only about incoming requests. there is no limitation on requests going out from container to outside world. there is only limitation on the incoming requests to the container. for container to enable incoming traffic we need to do slight modification on docker run command. port mapping is strictly runtime constraint. 

docker run with port mapping:
docker run -p <route incoming requests to this port on localhost to>:<this port inside the container> <imageid/name>
docker run -p 8080:8080 <imageid/name>

docker run -p 8080:8080 hello-node


specifying working directory:
docker run -it hello-node sh
ls

WORKDIR <workdirector relative path>
WORKDIR /usr/app
<workdirector relative path>: any following command will be executed relative to this path in the container

Unnecessary rebuids:
for small change of source files we should not rebuild completely like running npm install etc.
so copy the dependencies first then the source files
as we installed dependencies first it will not invalidate the cache for dependencies and as later step copies the code files we can as many no of times as required.

Dockerfile:

#Specify a base image
FROM node:alpine

WORKDIR /usr/app

#Install some dependencies
COPY ./package.json ./

RUN npm install

COPY ./ ./

#Default command
CMD ["npm","start"]


Docker compose with Multiple Local containers:

visit count app:
browser
NodeApp
redis(visits=n)


Introducing Docker Compose:

docker run redis

options for connecting containers:
* Using Docker CLI's Network features
* Use Docker Compose

### Docker Componse:
* Separate CLI that gets installed along with Docker
* Used to start up multiple Docker containers at the same time.
* Automates some of the long-winded arguments we were passing to 'docker run'

Docker Compose Files:
Contains all the options we'd normally pass to docker-cli

Networking with Docker Compose:

Docker Compose Commands:
* docker-compose up   //equivalent to docker run <image>
* docker-compose up --build   //equivalent to docker build .  and docker run <image>

stopping docker compose containers:

docker compose makes it much easier to work with multiple containers.

to run a container in the backgroud: docker run -d redis

docker stop <containerid>

with docker componse we can automatically startup multiple containers in the background at same time and then close them all at same time with one single command.

Launch in background: docker-compose up -d

Stop containers: docker-compose down

container maintenance with Compose:

how to deal with containers that crash:
how to restart a container automatically that crashes with some error
automatic container restarts:

restart policies:
* "no": Never attempt to restart this container if it stops or crashes
* "always": If this container stops "for any reason" always attempt to restart it
* "on-failure": Only restart if the container stops with an error code
* "unless-stopped":  Always restart unless we(the developers) forcibly stop it


by default "no" restart policy is assigned to all containers. "no" restart policy means donot attempt to restart the container. 


docker-compose ps
//this command works in the directory where docker-compose file is available
//if we run from a directory it will be asking for which containers you need status as we don't have docker-componse file.
//it cannot figueout which container you are trying to findout.
//it need docker-compose file as reference to find out which container you are asking for.




Steps:

* create nodejs webapp
* create a dockerfile
* build image from dockerfile
* run image as container
* connect to webapp from a browser


we raise pull request from feature to master.
Travis CI is a continuous integration provider

Docker's Purpose:


Project Generation:
node -v

Instead of this:

npm install -g create-react-app

create-react-app frontend

We need to run this command:

npx create-react-app frontend


necessary commands:
commands to interact with project-
* npm run start: startup a development server. For development use only
* npm run test: Runs tests associated with the project
* npm run build: Builds a production version of the application


In development env:
npm run start

In production env:
npm run build


Dockerfile.dev:
FROM node:alpine

WORKDIR '/app'

COPY package.json

RUN npm install

COPY . .

CMD ["npm","run","start"]


when we run below command:
docker build .
//we gets unable to find Dockerfile

instead run below command:
docker build -f Dockerfile.dev .


Duplicating Dependencies:


React App exists Immediately with Docker Run command:

Due to a recent update in the Create React App library, we will need to change how we start our containers.

In the upcoming lecture, you'll need to add the -it flag to run the container in interactive mode:

docker run -it -p 3000:3000 CONTAINER_ID


starting a container:

docker run <imageid>

docker run -p 3000:3000 <imageid>


inorder to reflect one small change in docker. we need to rebuild our complete image. instead we have a clever solution.

Docker Volumes:

instead of copying the snapshot of the source code to each container we can make a small change in docker run command that we use during startup or running container. By adjusting the command we are going to use a feature called Docker volumes. We are going to use a palceholder inside the docker container. instead of copying the sourcefiles snapshot we are going to use references in docker container and gives us access to the files and folders inside the folder of local machine. this is similar to the kind of port mapping we used.

We docker volume we can set the mapping from a holder inside the container to the folder outside the container
sometimes setting docker volume is till pain just because of the syntax we use. 

docker run -p 3000:3000 -v /app/node_modules -v $(pwd):/app <imageid>

docker run -p 3000:3000 -v <localpath> -v <containerpath> <imageid>

docker run -p 3000:3000 -v $(pwd):/app  imageid

docker-compose:
version: '3'
services:
    redis-server:
        image: 'redis'
    node-app:
        #restart: always
        #restart: on-failure
        restart: 'no'
        build: .
        ports:
            - "4001:8081"


docker-compose down && docker-compose up --build

docker run -p 3000:3000 -v /app/node_modules -v $(pwd):/app <imageid>

shorthand with dockercompose to execute docker run command:
* version: '3'
* services:
*     web:
*         build: .
*         ports:
*             - "3000:3000"
*         volumes:
*             - /app/node_modules
*             - .:/app  

execute above docker compose file with command: docker-compose up
whole purpose of docker compose is to make execution of docker run easier.
With above command execution we get error if we have different name for Dockerfile. We need to Override Dockerfile selection.
context defines the folder from where code files/folders need to be pulled from. If there are nested project need to define the root folder of project to context.

 version: '3'
 services:
     web:
         build:
               context: <. or reactprojectrootfoldername>
               dockerfile: Dockerfile.dev
         ports:
             - "3000:3000"
         volumes:
             - /app/node_modules
             - .:/app  

If you are using any version of Windows and your React app is not automatically reloading after a code change, you can add this environment variable to your compose file:

services:
  web:
    environment:
      - CHOKIDAR_USEPOLLING=true


Do we need to copy?
After Volume Mounting System we don't need to copy the code into docker container but it is a good practice to keep COPY command to copy the source code to docker container.

* npm run start: starts up a development server. for development use only
* npm run test: Runs tests associated with the project
* npm run build: Builds a production version of the application.


We are going to use Travis CI which is a continuous integration tool for running tests.
1. docker build -f Dockerfile.dev .
1. docker run CMD ["npm","run","start"]
1. docker run -it <imageid> npm run test
 here we are overriding default run command by giving  npm run test while running docker image.


Live Updating Tests:
we can use existing container to run dynamic tests.
* docker exec -it <containerid> npm run test



version: '3' 
services: 
	web: 
		build: 
			context: <. or reactprojectrootfoldername> 
			dockerfile: Dockerfile.dev 
		ports: 
			- "3000:3000" 
		volumes: 
			- /app/node_modules 
			- .:/app
	tests:
		build:
			context: .
			dockerfile: Dockerfile.dev
		volumes:
			- /app/node_modules
			- .:/app
		command:["npm","run","test"]
		

docker-compose up --build


docker attach will by default attach our terminal to stdin of the primary process running inside the container.
primary process is the one with process id as 1 when we run ps on the shell of container.
docker exec -it <containerid> sh
ps


Need for Nginx:





