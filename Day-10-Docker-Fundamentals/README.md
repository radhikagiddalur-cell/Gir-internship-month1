# Day 10 · Docker Fundamentals & Docker Run

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 12 December 2026  
**Topic:** Docker Fundamentals and implementation  


## By these class, I learnt :-

- Differentiate images and containers.
- Run Docker containers.
- Understand container ports and lifecycle.
- Explain Docker tools, architecture, and Docker vs virtual machines.
- Understand containerization and how Docker packages applications into isolated environments.
- 
## Focus :-

`Docker Engine` · `Images` · `Containers` · `Docker run` · `Port mapping` · `Docker architecture` · `Container lifecycle`

---

## 1. What is a container?

A **container** is an isolated environment in which an application and the files, libraries, and settings it needs can run. Containers share the host operating system's kernel while isolating application processes and their environment.

In simple words, a container helps an application run in a consistent environment without installing all its dependencies directly on the host computer.

## 2. What is Docker?

**Docker** is a platform and set of tools used to build, distribute, and run applications in containers. It helps package an application with its dependencies so it can run consistently across supported environments.

### Why do we use Docker?

- **Consistency:** reduces differences between development, testing, and production.
- **Isolation:** applications run in separate containers.
- **Portability:** images can be shared through registries and run on compatible environments.
- **Efficiency:** containers generally use fewer resources and start faster than full virtual machines.
- **Repeatability:** the same image can create multiple containers.
- **Deployment:** provides a predictable way to package and operate applications.

## 3. Docker tools

- **Docker CLI:** command-line interface for commands such as `docker run`, `docker ps`, and `docker stop`.
- **Docker Engine:** core technology used to build and run containers.
- **Docker Desktop:** application for using Docker on Windows and macOS, and optionally Linux; includes settings and a graphical interface.
- **Docker Hub:** public registry for finding and sharing container images. Private registries are also available.
- **Docker Compose:** tool for defining and running multi-service applications using a Compose YAML file.
- **Dockerfile:** text file containing instructions to build a Docker image.

## 4. What is Docker Engine?

**Docker Engine** is the core client-server technology used to build and run containers.

Its main parts are:

1. **Docker client:** accepts commands, usually through the `docker` CLI.
2. **Docker daemon (`dockerd`):** background service that manages images, containers, networks, and volumes.
3. **Docker REST API:** communication interface used by the client and other tools to communicate with the daemon.

The daemon works with lower-level components, commonly including `containerd` and an OCI runtime such as `runc`, to manage container execution.

## 5. Docker architecture

Docker generally follows a client-server architecture.

```text
                 User
                  |
             Docker CLI
                  |
             Docker API
                  |
           Docker Daemon
              dockerd
                  |
              containerd
                  |
                runc
                  |
             Containers

       Docker Hub / Image Registry
                  |
          Pull and push images
```

### How it works

1. The user enters a command, such as `docker run nginx`.
2. The Docker CLI sends the request to the Docker daemon through the Docker API.
3. The daemon checks whether the required image is available locally.
4. If the image is missing, Docker can download it from a configured registry.
5. Docker creates and starts a container from the image.
6. The application runs inside the container.

**Remember:** Docker Hub is a registry for storing and sharing images. It is not the Docker daemon.

## 6. What is a Docker image?

A **Docker image** is a read-only template used to create containers. It contains application files, filesystem content, and configuration needed to start the container.

Examples:

- `nginx` — web server.
- `ubuntu` — Ubuntu-based Linux filesystem.
- `redis` — in-memory data store.
- `mysql` — MySQL database server.

Images can be built from a Dockerfile or downloaded from a registry.

```bash
docker pull nginx
```

**Explanation:** Downloads the Nginx image from the default registry if it is not already available locally.

## 7. What is a Docker container?

A **Docker container** is a runnable instance of an image. An image is the template; a container is the instance created from it. Multiple containers can be created from the same image.

A container has its own writable layer, but data that must survive container removal should be stored using a volume or other persistent storage.

### Image vs container

| Docker image | Docker container |
|---|---|
| Read-only template | Instance created from an image |
| Used to create containers | Runs or has run an application |
| Stored locally or in a registry | Managed by Docker Engine |
| Multiple containers can use one image | Each container has its own lifecycle |

## 8. Docker vs Virtual Machine

Both containers and virtual machines isolate workloads, but they work differently.

**Virtual machine architecture**

```text
Physical Hardware
       |
    Host OS
       |
   Hypervisor
       |
  Guest OS + App
  Guest OS + App
```

**Container architecture**

```text
Physical Hardware
       |
    Host OS
       |
  Container Engine
       |
  App + Dependencies
  App + Dependencies
```

| Docker containers | Virtual machines |
|---|---|
| Share the host OS kernel | Each VM runs its own guest OS kernel |
| Usually lightweight | Usually require more resources |
| Usually start quickly | Often take longer to boot |
| Package app and dependencies | Include a full guest operating system |
| Useful for portable app deployment | Useful when a separate OS or kernel is needed |

**Important:** Containers are not identical to full virtual machines. Their isolation and security depend on correct configuration and the host platform.

## 9. What is `docker run`?

`docker run` creates a new container from an image and starts it.

Syntax:

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

Example:

```bash
docker run hello-world
```

**Explanation:**

1. Docker checks whether the `hello-world` image is available locally.
2. If missing, Docker downloads it from the configured registry.
3. Docker creates a container from the image.
4. The container runs its configured command and displays a message.
5. The container normally exits after the command finishes.

## 10. Important Docker commands

Run commands in a terminal where Docker is installed and the Docker Engine is running.

### Check Docker installation

```bash
docker --version
docker version
docker info
```

- `docker --version` — displays Docker CLI version.
- `docker version` — displays client and server version information.
- `docker info` — displays Docker Engine and environment information.

### Download an image

```bash
docker pull nginx
```

Downloads the Nginx image from the default registry.

### List downloaded images

```bash
docker images
```

Displays locally available images, including repository, tag, ID, and size.

### Run a simple container

```bash
docker run hello-world
```

Runs an example container to confirm Docker can download an image and start a container.

### Run in detached mode

```bash
docker run -d nginx
```

Starts an Nginx container in the background. `-d` means detached mode.

### Give a container a name

```bash
docker run -d --name my-nginx nginx
```

Creates and starts a container named `my-nginx`.

### List running containers

```bash
docker ps
```

Shows containers that are currently running.

### List all containers

```bash
docker ps -a
```

Shows running and stopped containers.

### View logs

```bash
docker logs my-nginx
```

Displays output from the container. Use `docker logs -f my-nginx` to follow new output.

### Open a shell inside a running container

```bash
docker exec -it my-nginx sh
```

Starts an interactive shell inside the container. Type `exit` to leave. The available shell depends on the image.

### Stop a container

```bash
docker stop my-nginx
```

Gracefully asks the container's main process to stop.

### Start a stopped container

```bash
docker start my-nginx
```

Starts an existing stopped container.

### Restart a container

```bash
docker restart my-nginx
```

Stops and starts the existing container.

### Remove a container

```bash
docker rm my-nginx
```

Removes a stopped container. Stop it first if it is still running.

### Remove an image

```bash
docker rmi nginx
```

Removes the local image if it is not being used by a container and no other restriction prevents removal.

## 11. What is port mapping?

A container may listen on a port inside its own network environment. **Port mapping** makes a container port reachable through a port on the Docker host.

Syntax:

```bash
docker run -d -p HOST_PORT:CONTAINER_PORT IMAGE
```

Example:

```bash
docker run -d --name web-app -p 8080:80 nginx
```

- `8080` — port on the host computer.
- `80` — port inside the container, where Nginx listens.
- `-p` — publishes/maps the container port to the host.
- `nginx` — image used to create the container.

Open this address on the Docker host:

```text
http://localhost:8080
```

Docker forwards traffic received on host port `8080` to container port `80`.

Another example:

```bash
docker run -d --name web-test -p 8081:80 nginx
```

Open `http://localhost:8081`.

**Remember:** the syntax is host port first, container port second. If the host port is already in use, choose another available port. Depending on network and firewall settings, a published port may be reachable by other devices; expose only services that should be accessible.

## 12. Docker container lifecycle

A container can move through different states.

```text
          docker run
              |
           Created
              |
           Running
          /   |    \
       stop  exit  restart
        |     |       |
     Stopped Exited   Running
        |
      start
        |
     Running

 docker rm (after stopped)
        |
     Removed
```

Common lifecycle commands:

| Command | Purpose |
|---|---|
| `docker create` | Creates a container without starting it. |
| `docker start` | Starts an existing stopped container. |
| `docker run` | Creates and starts a new container. |
| `docker stop` | Gracefully stops a running container. |
| `docker restart` | Restarts a container. |
| `docker pause` | Suspends processes in a running container. |
| `docker unpause` | Resumes a paused container. |
| `docker kill` | Immediately sends a kill signal to the main process. |
| `docker rm` | Removes a stopped container. |

A container whose main process finishes enters the exited state. It remains listed by `docker ps -a` until removed.

## 13. Practical steps :-

### Step 0 — Launch an Ec2 Instance and connect
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 17 52 PM" src="https://github.com/user-attachments/assets/69a162a7-b5c2-4783-a438-32c94ade87a8" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 17 38 PM" src="https://github.com/user-attachments/assets/7a4ee2a1-f9e1-47a8-bf78-7d1259e53c99" />
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 55 08 PM" src="https://github.com/user-attachments/assets/48f48a8a-5823-472a-b384-cbb650d6c0a6" />


### Step 1 — Check Docker
<img width="1470" height="956" alt="Screenshot 2026-12-12 at 9 21 48 PM" src="https://github.com/user-attachments/assets/777d7b5c-9b65-4ad8-ab77-b645ec292473" />
<img width="1470" height="956" alt="Screenshot 2026-12-12 at 9 22 25 PM" src="https://github.com/user-attachments/assets/172f165a-f48f-4b2e-af53-6633d8c28456" />
<img width="1470" height="956" alt="Screenshot 2026-12-12 at 9 22 31 PM" src="https://github.com/user-attachments/assets/489b8c52-1165-4e82-a85f-4a62fe5605a7" />
<img width="1470" height="956" alt="Screenshot 2026-12-12 at 9 22 36 PM" src="https://github.com/user-attachments/assets/c345e613-83b5-44cd-baa6-44c4eb7dd603" />

```bash
docker --version
docker info
```

**Explanation:** Confirms that the Docker CLI is installed and can communicate with Docker Engine. If the daemon is unavailable, start Docker Desktop or the Docker service for your system.

### Step 2 — Download an image

```bash
docker pull nginx
```

**Explanation:** Downloads the Nginx image from the default registry.

### Step 3 — Check available images

```bash
docker images
```

**Explanation:** Confirms that the Nginx image is available locally.

### Step 4 — Run a container

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

**Explanation:**

- `docker run` creates and starts a container.
- `-d` runs it in the background.
- `--name my-nginx` gives it a readable name.
- `-p 8080:80` maps host port `8080` to container port `80`.
- `nginx` is the image used.

### Step 5 — Check running containers

```bash
docker ps
```

**Explanation:** Confirms that `my-nginx` is running and shows its published port.

### Step 6 — Open the application

Open `http://localhost:8080` in a browser on the Docker host.

**Explanation:** If the container started successfully and the port is reachable, the Nginx welcome page should appear.

### Step 7 — View container logs

```bash
docker logs my-nginx
```

**Explanation:** Displays container output and can help diagnose startup or application problems.

### Step 8 — Enter the container

```bash
docker exec -it my-nginx sh
```

**Explanation:** Opens an interactive shell inside the running container. Run `exit` to return to your host terminal.

### Step 9 — Stop the container

```bash
docker stop my-nginx
```

**Explanation:** Stops the running container gracefully.

### Step 10 — Start the container again

```bash
docker start my-nginx
```

**Explanation:** Starts the same existing container again.

### Step 11 — Restart the container

```bash
docker restart my-nginx
```

**Explanation:** Restarts the existing container.

### Step 12 — Remove the container

```bash
docker stop my-nginx
docker rm my-nginx
```

**Explanation:** Stops the container if necessary and removes it. Removing a container does not automatically remove its image.

### Step 13 — Remove the image (optional)

```bash
docker rmi nginx
```

**Explanation:** Removes the local Nginx image if it is no longer needed and is not being used by another container.

## 14. Troubleshooting notes

- **Cannot connect to Docker daemon:** make sure Docker Desktop or the Docker Engine service is running.
- **Port is already allocated:** another process or container may be using the host port. Choose another host port, such as `8081`.
- **Container exits immediately:** inspect it using `docker ps -a` and view output using `docker logs CONTAINER_NAME`.
- **Image not found:** check the image name and tag, and confirm registry connectivity.
- **Command not found:** check that Docker is installed and its CLI is available in the terminal PATH.

## 15. Day 10 summary

- A container is an isolated environment for running an application.
- Docker helps build, share, and run applications in containers.
- Docker Engine manages images, containers, networks, and volumes.
- Docker architecture includes the CLI client, REST API, daemon, and lower-level container components.
- An image is a read-only template; a container is an instance created from it.
- Containers share the host OS kernel, while virtual machines run a guest operating system.
- `docker run` creates and starts a container.
- `docker ps` lists running containers; `docker ps -a` lists all containers.
- Port mapping uses `-p HOST_PORT:CONTAINER_PORT`.
- Containers can be started, stopped, restarted, inspected, and removed.

## Commands practised / reference

```bash
docker --version
docker version
docker info
docker pull nginx
docker images
docker run hello-world
docker run -d --name my-nginx -p 8080:80 nginx
docker ps
docker ps -a
docker logs my-nginx
docker exec -it my-nginx sh
docker stop my-nginx
docker start my-nginx
docker restart my-nginx
docker rm my-nginx
docker rmi nginx
```

---

**Day 10 completed — Docker Fundamentals & Docker Run**  
*Topics: Containers, Docker tools, Docker vs Virtual Machines, Docker architecture, images, Docker run, port mapping, and container lifecycle.*
