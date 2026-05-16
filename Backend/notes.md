 Docker Cheat Sheet for Beginners
This cheat sheet is designed to help you quickly grasp the essential Docker
commands and concepts you'll need as a beginner, especially when working with
MERN stack development and DevOps workflows.
Section 1: Need to Know Docker Commands
These are the commands you'll be using almost every day. Think of these as your
Docker alphabet.
Command Description Common Options

docker build . -
t <image-name>

Builds a Docker
image from a
Dockerfile in the
current directory
( . ).

-t <image-name> : Tags the image with a name

and optionally a tag (e.g., my-app:v1 ). --no-
cache : Builds the image without using cached

layers. --build-arg <ARG=value> : Sets build-
time variables.

docker run
<image-name>

Runs a container
based on a Docker
image.

-d : Runs the container in detached mode (in

the background). -p <host-port>:<container-
port> : Maps a host port to a container port

(e.g., -p 8080:3000 ). --name <container-
name> : Assigns a name to the container. -v

<host-path>:<container-path> : Mounts a host
directory as a volume in the container. -e
<ENV_VAR=value> : Sets environment variables in
the container. --rm : Automatically removes the
container when it exits.

docker pull
<image-name>

Pulls an image from
a Docker registry
(like Docker Hub) to
your local machine.

<image-name> : The name of the image to pull
(e.g., node:latest , mongo:latest ).

Notes 2

docker push
<image-name>

Pushes an image
from your local
machine to a
Docker registry.

<image-name> : The name of the image to push.
You usually need to be logged in ( docker
login ).

docker images

Lists all Docker
images available on
your local machine.

-a : Shows all images, including intermediate
image layers. -q : Shows only image IDs.

docker ps

Lists running
containers.

-a : Shows all containers, including stopped
ones. -q : Shows only container IDs. -f
<filter=value> : Filters containers based on
conditions (e.g., -f status=running ).

docker stop
<container-id or
container-name>

Stops a running
container.

<container-id or container-name> : You can
use either the container ID or the name.

docker rm
<container-id or
container-name>

Removes a stopped
container.

<container-id or container-name> : You can
remove multiple containers at once by listing
their IDs or names. -f : Force remove a running
container (use with caution!).

docker rmi
<image-id or
image-name>

Removes a Docker
image.

<image-id or image-name> : You can remove
multiple images at once. -f : Force remove an
image, even if it's used by containers (use with
caution!).

docker logs
<container-id or
container-name>

Shows the logs of a
container. Useful for
debugging.

<container-id or container-name> : Shows
logs for the specified container. -f : Follow log
output in real-time (like tail -f ). --tail
<number> : Shows the last N lines of logs.

Explanation of Key Concepts from "Need to Know" Commands:
Image: Think of a Docker image as a blueprint or a template. It contains
everything needed to run an application: code, runtime, libraries, environment
variables, and configuration files. Images are read-only and are the basis for
creating containers.
Container: A container is a running instance of an image. It's like taking the
blueprint (image) and building a house (container). Containers are isolated
from each other and from the host system, providing a consistent and portable
environment for applications.

Notes 3

Dockerfile: This is a text file that contains instructions to build a Docker
image. It specifies the base image, commands to install software, copy files,
set environment variables, and define what command to run when the
container starts.
Docker Hub/Registry: A registry is a storage and distribution system for
Docker images. Docker Hub (https://hub.docker.com/) is the default public
registry where you can find and share images. You can also have private
registries for your organization.
Example Scenario for "Need to Know" Commands:
Let's say you have a simple Node.js application and you want to Dockerize it.
1. Create a Dockerfile: In your application directory, create a file named
Dockerfile with instructions to set up your Node.js app environment.
2. Build the image: Run docker build . -t my-node-app in your terminal from the
same directory as your Dockerfile. This builds an image named my-node-app .
3. Run a container: Run docker run -d -p 8080:3000 my-node-app . This starts a
container in detached mode, mapping port 8080 on your host to port 3000 in
the container (assuming your Node.js app runs on port 3000).
4. Check if it's running: Use docker ps to see if your container is running.
5. View logs: If something is not working, use docker logs <container-id> to check
the container's logs for errors.
6. Stop the container: When you're done, use docker stop <container-id> to stop it.

7. Remove the container: If you don't need it anymore, use docker rm <container-
id> to remove the stopped container.

8. Remove the image: If you want to clean up, use docker rmi my-node-app to
remove the image.
Section 2: Good to Know Docker Commands
These commands are not used as frequently as the "Need to Know" ones, but
they are very helpful for managing and understanding your Docker environment
more effectively.

Notes 4

Command Description Common Options

docker exec -

it <container-
id or

container-name>
<command>

Executes a
command in a
running
container.
Useful for
debugging or
interacting with
a container.

-it : Allocates a pseudo-TTY connected to stdin and
keeps stdin open, even if not attached (interactive
mode). <command> : The command to execute (e.g.,
bash , sh , node -v ). -u <user> : Run the command
as a specific user.

docker inspect
<container-id
or image-name>

Displays
detailed
information
about a
container or an
image in JSON
format.

<container-id or image-name> : Specify the
container or image to inspect. -f
'{{.NetworkSettings.IPAddress}}' : Use Go
templates to extract specific information, like the
container's IP address.

docker stats

Displays live
resource usage
statistics for
containers.

--all or -a : Show stats for all containers, not just
running ones. --no-stream : Disable streaming stats
and only show the current stats. --format "table
{{.Container}}\\t{{.CPUPerc}}\\t{{.MemUsage}}" :
Customize the output format.

docker network
ls

Lists Docker
networks.

-q : Only display network IDs. --filter
<filter=value> : Filter networks based on conditions.

docker network
inspect
<network-name>

Displays
detailed
information
about a Docker
network.

<network-name> : The name or ID of the network to
inspect.

docker volume
ls

Lists Docker
volumes.

-q : Only display volume names. --filter
<filter=value> : Filter volumes based on conditions.

docker volume
inspect
<volume-name>

Displays
detailed
information
about a Docker
volume.

<volume-name> : The name of the volume to inspect.

Notes 5

docker-compose
up

Builds,
(re)creates,
starts, and
attaches to
containers for a
service defined

in a docker-
compose.yml file.

-d : Run containers in detached mode (in the
background). --build : Force rebuild images even if
they are already built. --scale <service>=<num> :
Scale a service to a specific number of instances. -f
<compose-file> : Specify a different compose file
path.

docker-compose
down

Stops and
removes
containers,
networks,
volumes, and
images created

by docker-
compose up .

--rmi <type> : Remove images after stopping
containers ( local , all ). -v : Remove named
volumes declared in the volumes section of the
Compose file. -f <compose-file> : Specify a different
compose file path.

Explanation of Key Concepts from "Good to Know" Commands:
Docker Compose: A tool for defining and running multi-container Docker
applications. You use a docker-compose.yml file to configure your application's
services, networks, and volumes. Docker Compose then manages the entire

application lifecycle with simple commands like docker-compose up and docker-
compose down . This is extremely useful for setting up local development

environments that mirror production setups.
Networks: Docker networks allow containers to communicate with each other.
By default, Docker provides a bridge network, but you can create custom
networks to isolate applications or enable communication between specific
sets of containers.
Volumes: Volumes are the preferred mechanism for persisting data generated
by and used by Docker containers. Unlike bind mounts, volumes are managed
by Docker and can be more easily backed up, restored, or migrated. Volumes
are useful for databases, application data, and shared storage between
containers.
docker exec for debugging: When a containerized application isn't behaving as
expected, docker exec -it <container-id> bash is your go-to command. It gives

Notes 6

you a shell inside the running container, allowing you to inspect files, run
commands, and troubleshoot directly within the container's environment.
Example Scenario for "Good to Know" Commands:
Let's extend our Node.js app example to include a MongoDB database using
Docker Compose.
1. Create docker-compose.yml : In your project root, create a docker-compose.yml file to
define your Node.js app and MongoDB service.
version: '3.8'
services:
app:
build: .
ports:
- "8080:3000"
environment:
MONGODB_URI: mongodb://db:27017/mydb
depends_on:
- db
db:
image: mongo:latest
ports:
- "27017:27017"
volumes:
- mongodb_data:/data/db
volumes:
mongodb_data:

2. Start services: Run docker-compose up -d from the directory containing docker-
compose.yml . This builds the Node.js app image (if needed based on your

Dockerfile), pulls the MongoDB image, creates containers for both, and starts
them in detached mode. Docker Compose also sets up a network so the app
service can access the db service using the service name db as the
hostname.

Notes 7

3. Check services: Use docker-compose ps to see the status of your services
(containers).
4. View app logs: Use docker-compose logs app to see the logs of your Node.js
application container.
5. Access MongoDB shell: To debug MongoDB inside the container, use docker
exec -it <db_container_id> bash . Once inside, you can run mongo to access the
MongoDB shell. You can find the <db_container_id> using docker ps .
6. Stop and remove everything: When you're done, use docker-compose down to

stop and remove all containers, networks, and volumes defined in your docker-
compose.yml .

Section 3: Essential Dockerfile Instructions
When you're building your own Docker images, you'll be writing Dockerfiles. Here
are some of the most important instructions you'll use.
Instruction Description Example

FROM <image>

Specifies the base image for your build.
It's the starting point for creating your
image.

FROM node:16-alpine
(Starts from a Node.js
image based on Alpine
Linux)

RUN <command>

Executes commands inside the
container during the image build
process. Often used for installing
packages.

RUN apt-get update &&
apt-get install -y --
no-install-recommends
python3

COPY <src> <dest>

Copies files and directories from the
host machine to the container's
filesystem.

COPY . /app (Copies
everything from the
current directory to
/app in the container)

WORKDIR <path>

Sets the working directory for
subsequent instructions like RUN , CMD ,
ENTRYPOINT , COPY , and ADD .

WORKDIR /app (Sets the
working directory to
/app inside the
container)

EXPOSE <port>

Declares which ports the container will
listen on at runtime. It's more like
documentation.

EXPOSE 3000 (Indicates
the container will listen
on port 3000)

Notes 8

CMD ["executable",
"param1",
"param2"]

Specifies the default command to run
when the container starts. There should
be only one CMD instruction in a
Dockerfile. If you have multiple, only the
last one will take effect.

CMD ["node",
"server.js"] (Runs
node server.js when
the container starts)

ENTRYPOINT
["executable",
"param1",
"param2"]

Configures a container that will run as
an executable. Similar to CMD , but
ENTRYPOINT commands are not easily

overridden by docker run command-
line arguments. Often used in

combination with CMD to provide default
arguments.

ENTRYPOINT

["/app/start-
script.sh"] (Runs

/app/start-script.sh
as the entrypoint)

ENV <key> <value>

Sets environment variables inside the
container.

ENV NODE_ENV
production (Sets
NODE_ENV environment
variable to production )

ARG <variable>=
<default_value>

Defines build-time variables that users
can pass at image build time using --
build-arg .

ARG NODE_VERSION=16
(Defines a build
argument for Node.js
version)

Example Dockerfile for a Node.js Application:
# Use an official Node.js runtime as a parent image
FROM node:16-alpine
# Set the working directory in the container
WORKDIR /app
# Copy package.json and package-lock.json to the working dire
ctory
COPY package*.json ./
# Install application dependencies
RUN npm install
# Copy application source code to the working directory

Notes 9

COPY . .
# Expose port 3000 for the Node.js application
EXPOSE 3000
# Define environment variable
ENV NODE_ENV production
# Command to run the application
CMD ["npm", "start"]

Section 4: Docker Optimization Tips for Beginners
Here are a few simple tips to make your Docker usage more efficient, especially
when starting out:
1. Use Slim Base Images: Start with lightweight base images like Alpine Linux
based images (e.g., node:alpine , python:alpine ). They are smaller in size, which
means faster downloads and smaller image sizes overall.
2. Layer Caching: Docker uses layers to build images. Instructions in your
Dockerfile create layers. Docker caches these layers. If a layer hasn't changed
since the last build, Docker reuses the cached layer, speeding up the build
process. Order your Dockerfile instructions to take advantage of caching. Put
instructions that change less frequently (like installing dependencies) earlier in
the Dockerfile.
3. Multi-stage Builds: For compiled languages or applications that require build
tools only during the build process but not at runtime, use multi-stage builds.
This helps create smaller, more secure final images by separating the build
environment from the runtime environment.
4. .dockerignore File: Just like .gitignore for Git, create a .dockerignore file in the
same directory as your Dockerfile. List files and directories that are not
needed in your Docker image (e.g., node\_modules, local development files,
etc.). This reduces the image size and speeds up the build process by
avoiding unnecessary file copying.

Notes 10

5. Keep Images Small: Smaller images are faster to pull, push, and deploy. Only
include what's necessary in your images. Avoid installing unnecessary tools or
dependencies.
6. Use Specific Image Tags: Instead of using latest tag for images (e.g.,
node:latest ), use specific version tags (e.g., node:16.13.1-alpine ). This ensures
consistency and avoids unexpected changes when the latest tag is updated
to a newer version.
7. Clean Up Unused Resources: Regularly clean up stopped containers, unused
images, networks, and volumes to free up disk space. Use commands like
docker system prune (be careful with this one, it removes everything unused!) or
individual docker rm , docker rmi , docker network rm , docker volume rm commands.
Example of .dockerignore file:
node_modules
npm-debug.log
.git
.idea

And there you have it! A Docker cheat sheet for beginners covering essential
commands, Dockerfile instructions, and some basic optimization tips. Remember,
the best way to learn is by doing. Try out these commands, build your own
Dockerfiles, and experiment. Don't hesitate to ask if you have any questions as
you practice! Happy Dockering!