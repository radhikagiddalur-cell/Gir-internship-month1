# Day 11 · Dockerfile

Learn how to define reproducible application environments using Dockerfiles.

## By the end of this session, I learnt

- Understand why a Dockerfile is required.
- Understand the Docker image and container lifecycle.
- Understand important Dockerfile instructions.
- Build a custom Docker image for a Java Spring Boot application.
- Run an application from a Docker image.
- Deploy and run a Java application on an AWS EC2 instance.
- Verify Docker images, containers, application startup and port mapping.

## Topics

**Dockerfile, FROM, LABEL, WORKDIR, COPY, RUN, EXPOSE, ENTRYPOINT, Docker build, Docker image, Docker container, EC2, Spring Boot, Maven, application ports**

---

## 1. Introduction

A Dockerfile is a text file containing a set of instructions used by Docker to build a Docker image.

Instead of manually installing the required runtime and configuring the application every time, we describe the environment and application packaging steps in a Dockerfile. Docker uses these instructions to create an image. A container is then started from that image.

### Why do we need a Dockerfile?

Without a Dockerfile, developers may need to manually repeat application setup steps on different machines. This can lead to differences in Java versions, dependencies, configurations and runtime environments.

A Dockerfile helps to:

- Automate application packaging.
- Keep build steps consistent and repeatable.
- Package the application with its required runtime environment.
- Make it easier to run the same image in different environments.
- Reduce manual setup work during deployment.

## 2. Docker image and container lifecycle

The practical workflow covered in this session can be understood as:

1. Prepare the Java Spring Boot project.
2. Write a Dockerfile.
3. Build a Docker image using `docker build`.
4. Check the generated image using `docker images`.
5. Create and start a container using `docker run`.
6. Check the running container using `docker ps`.
7. Access the application through its mapped port.
8. Stop or remove the container when it is no longer needed.

### Important difference

| Docker image | Docker container |
|---|---|
| A packaged, read-only template used to start containers. | A running or stopped instance created from an image. |
| Created using `docker build`. | Created and started using `docker run`. |
| Listed using `docker images`. | Running containers are listed using `docker ps`. |

## 3. Tools and technologies used

- **AWS EC2:** Cloud virtual machine used for the practical deployment.
- **Ubuntu:** Operating system running on the EC2 instance.
- **SSH:** Secure connection to the EC2 instance.
- **Java:** Runtime and language used by the application.
- **Spring Boot:** Java framework used to build the workshop application.
- **Maven:** Build tool used to compile, test and package the application.
- **Docker:** Platform used to build images and run containers.
- **Dockerfile:** Instructions used to build the custom image.
- **Terminal / Nano:** Used to execute commands and edit the Dockerfile.

## 4. Practical: Manually deploy the Java application on EC2

The trainer first explained the application deployment process and then demonstrated the Dockerfile-based packaging workflow using the `workshop_app` project.

### Step 1: Connect to the EC2 instance

From the local terminal, connect using the SSH private key provided for your EC2 instance:

```bash
chmod 400 Aws.pem
ssh -i Aws.pem ubuntu@<EC2-PUBLIC-IP>
```

Replace `<EC2-PUBLIC-IP>` with the public IPv4 address of your own EC2 instance. Use the actual key filename if it is different.

**What this does:**
- `chmod 400` restricts access to the private key file.
- `ssh` securely connects to the remote Ubuntu machine.
- `ubuntu` is the login user shown in the workshop terminal.

### Step 2: Navigate to the application directory

```bash
cd workshop_app
ls
```

The workshop directory contained files and folders similar to:

```text
Dockerfile
Dockerfile-bad
Dockerfile-org
README.md
pom.xml
src/
target/
```

**Explanation:**
- `cd workshop_app` enters the application directory.
- `ls` displays the files and folders.
- `pom.xml` contains Maven project configuration.
- `src/` contains the Java application source code.
- `target/` is the Maven build output directory.

### Step 3: Rename and inspect Dockerfile versions

The practical screenshot shows a Dockerfile being renamed to preserve an original copy:

```bash
mv Dockerfile Dockerfile-org
ls
```

Then a new Dockerfile was opened:

```bash
nano Dockerfile
```

To inspect its contents without opening an editor:

```bash
cat Dockerfile
```

**Explanation:**
- `mv` renames a file.
- `nano` opens a terminal text editor.
- `cat` displays file contents.

### Step 4: Write the Dockerfile

The workshop Dockerfile contained the following instructions:

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine

LABEL maintainer="Radhika"

WORKDIR /App

COPY . .

RUN mvn clean package

RUN cp target/workshop-app.jar /App

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

> Use the exact Maven base-image tag available in your environment. The tag above follows the workshop screenshot. If Docker cannot find that tag, check the image tag before building.

### Explanation of every Dockerfile instruction

#### 1. FROM

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine
```

- Selects the base image for the build.
- This image provides Maven and a Java 25 environment.
- Docker uses this image as the starting point for the custom image.

#### 2. LABEL

```dockerfile
LABEL maintainer="Radhika"
```

- Adds metadata to the Docker image.
- Here, the maintainer label is set to Radhika.
- Labels help identify and organize images.

#### 3. WORKDIR

```dockerfile
WORKDIR /App
```

- Creates or selects `/App` as the working directory inside the image.
- Subsequent commands run from this directory unless another working directory is specified.

#### 4. COPY

```dockerfile
COPY . .
```

- Copies the build context contents into the working directory inside the image.
- The first `.` means the current build context on the host.
- The second `.` means the current working directory inside the image.
- A `.dockerignore` file can be used to exclude unnecessary files from the build context.

#### 5. RUN

```dockerfile
RUN mvn clean package
```

- Executes a command while building the image.
- `mvn` runs Maven.
- `clean` removes previous build output.
- `package` compiles, tests and packages the project into an artifact.

#### 6. RUN – Copy the JAR

```dockerfile
RUN cp target/workshop-app.jar /App
```

- Copies the generated Spring Boot JAR into `/App`.
- The JAR filename must match the artifact actually generated by Maven.
- Check the `target/` directory if the filename differs.

#### 7. EXPOSE

```dockerfile
EXPOSE 8081
```

- Documents the port on which the application is expected to listen inside the container.
- It does not automatically publish the port to the EC2 host.
- Port publishing is done with `docker run -p`.

#### 8. ENTRYPOINT

```dockerfile
ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

- Defines the main command that runs when a container starts.
- `java` launches the Java runtime.
- `-jar` tells Java to run an executable JAR.
- `workshop-app.jar` is the application artifact.

### Save and exit Nano

1. Press `Ctrl + O` to save.
2. Press `Enter` to confirm the filename.
3. Press `Ctrl + X` to exit.

Check the file:

```bash
cat Dockerfile
```

## 5. Build the Spring Boot application and Docker image

### Step 1: Understand the Maven build

The Dockerfile runs:

```bash
mvn clean package
```

Maven performs the build and packages the application. In the workshop output, Maven reported:

```text
BUILD SUCCESS
```

The screenshot also shows the Spring Boot artifact being repackaged as:

```text
/app/target/workshop-app.jar
```

### Step 2: Build the Docker image

Run this command from inside the directory containing the Dockerfile:

```bash
docker build -t workshop-app:v2 .
```

**Command explanation:**

| Part | Meaning |
|---|---|
| `docker build` | Builds a Docker image. |
| `-t` | Assigns a name and tag to the image. |
| `workshop-app` | Image name. |
| `v2` | Image version tag. |
| `.` | Uses the current directory as the build context. |

**Important practical point:** The final dot (`.`) is required. The screenshot shows an initial error because the build command was entered without the build context:

```text
docker: 'docker build' requires 1 argument
```

Correct command:

```bash
docker build -t workshop-app:v2 .
```

During the build, Docker processes the Dockerfile instructions and may download the required base image layers. The workshop screenshot shows the build reaching all 8 steps and ending with:

```text
Successfully built <image-id>
Successfully tagged workshop-app:v2
```

This indicates that the image was created successfully.

### Step 3: List Docker images

```bash
docker images
```

This displays the images available locally.

The workshop output included entries such as:

```text
eclipse-temurin:21-jre-alpine
hello-world:latest
maven:4.0.0-rc-7-eclipse-temurin-25-alpine
workshop-app:v1
workshop-app:v2
```

The important result for this practical is:

```text
workshop-app:v2
```

The image tag identifies the custom image version created during the session.

## 6. Run the Docker container

### Method 1: Run in the foreground (shown in the practical)

```bash
docker run workshop-app:v2
```

This starts the container and displays the Spring Boot application logs in the terminal.

The screenshot shows:

```text
:: Spring Boot :: (v3.5.16)
Tomcat started on port 8081 (http)
Started WorkshopApplication
```

This confirms that the Spring Boot application started inside the container.

Press `Ctrl + C` to stop a foreground container.

**Note:** This command does not publish port 8081 to the EC2 host. It is useful for checking startup logs, but it is not the command to use when accessing the application from a browser outside the container.

### Method 2: Run in detached mode with port mapping

For browser access, use:

```bash
docker run -d --name workshop-app -p 8081:8081 workshop-app:v2
```

**Explanation:**

| Option | Meaning |
|---|---|
| `-d` | Runs the container in the background. |
| `--name workshop-app` | Gives the container a readable name. |
| `-p 8081:8081` | Maps EC2 host port 8081 to container port 8081. |
| `workshop-app:v2` | Image used to create the container. |

The port mapping follows this format:

```text
-p HOST_PORT:CONTAINER_PORT
```

### Step 3: Verify the running container

```bash
docker ps
```

This lists currently running containers.

To list both running and stopped containers:

```bash
docker ps -a
```

To view the application logs:

```bash
docker logs workshop-app
```

To follow logs continuously:

```bash
docker logs -f workshop-app
```

Press `Ctrl + C` to stop following the logs; this does not stop a detached container.

### Step 4: Access the application

If the application is listening on port 8081 and the container was started with the port mapping above, open:

```text
http://<EC2-PUBLIC-IP>:8081
```

Replace the placeholder with the EC2 public IPv4 address.

For browser access, the EC2 security group must allow inbound TCP traffic on port `8081`. For safer testing, restrict the source to your own public IP instead of allowing access from everywhere.

The screenshots establish that the application started on port 8081. They do not show a browser response or a verified public URL, so browser accessibility should be checked in your own EC2 environment.

## 7. Inspect a running container

The workshop screenshot also demonstrates entering a running container.

First, get the container ID:

```bash
docker ps
```

Then open a shell inside it:

```bash
docker exec -it <CONTAINER_ID> /bin/sh
```

Inside the container, inspect files:

```bash
ls
ls -a
ls -la
```

The screenshot shows application files such as:

```text
Dockerfile
Dockerfile-bad
Dockerfile-org
README.md
pom.xml
src/
target/
workshop-app.jar
```

Exit the container shell:

```bash
exit
```

**Note:** The container image in this practical is Alpine-based, so `/bin/sh` is generally available even when Bash is not installed.

## 8. Stop and remove the container

For a detached container:

```bash
docker stop workshop-app
```

Remove the stopped container:

```bash
docker rm workshop-app
```

If you used a container without a custom name, find its ID first:

```bash
docker ps -a
```

Then use:

```bash
docker stop <CONTAINER_ID>
docker rm <CONTAINER_ID>
```

To remove the image after its containers have been removed:

```bash
docker rmi workshop-app:v2
```

Do not run the removal commands unless you intend to remove those resources.

## 9. Common errors and their solutions

### Error 1: Docker build requires one argument

Incorrect:

```bash
docker build -t workshop-app:v2
```

Reason: Docker was not given a build context.

Correct:

```bash
docker build -t workshop-app:v2 .
```

### Error 2: Dockerfile not found

Reason: The command may have been executed from a directory that does not contain the Dockerfile.

Check:

```bash
pwd
ls
```

Navigate to the correct directory:

```bash
cd ~/workshop_app
```

Then build:

```bash
docker build -t workshop-app:v2 .
```

### Error 3: JAR file not found

Reason: The filename in the Dockerfile may not match the JAR generated by Maven.

Check:

```bash
ls -lh target/
```

Update the `cp` and `ENTRYPOINT` instructions to use the actual JAR filename.

### Error 4: Application is not accessible through the browser

Check the following:

1. The application started successfully.
2. The application listens on port 8081 inside the container.
3. The container was started with `-p 8081:8081`.
4. The EC2 security group allows inbound TCP port 8081 from your testing IP.
5. The EC2 instance and container are running.

Useful commands:

```bash
docker ps
docker logs workshop-app
```

### Error 5: Container name already in use

Check existing containers:

```bash
docker ps -a
```

If the old container is no longer needed, stop and remove it before reusing the name:

```bash
docker stop workshop-app
docker rm workshop-app
```

## 10. Complete command sequence – Quick revision

These are the main commands from the practical, arranged in execution order. Run them in the appropriate local or EC2 terminal.

```bash
# Connect to EC2 from your local machine
chmod 400 Aws.pem
ssh -i Aws.pem ubuntu@<EC2-PUBLIC-IP>

# Navigate to the project on EC2
cd workshop_app
ls

# Preserve the old Dockerfile and create/edit a new one
mv Dockerfile Dockerfile-org
nano Dockerfile

# Inspect Dockerfile
cat Dockerfile

# Build the Docker image
docker build -t workshop-app:v2 .

# List images
docker images

# Run in foreground to inspect startup logs
docker run workshop-app:v2

# For browser access, run in detached mode with port mapping
docker run -d --name workshop-app -p 8081:8081 workshop-app:v2

# Verify containers and logs
docker ps
docker ps -a
docker logs workshop-app

# Enter the running container
docker exec -it workshop-app /bin/sh

# Exit the container shell
exit

# Stop and remove the container when finished
docker stop workshop-app
docker rm workshop-app
```

**Important:** The foreground and detached `docker run` commands are alternative ways to start the application. Do not run both with the same container name. If the foreground container is still running, stop it before starting the detached version.

## 11. Practical screenshots

The screenshots below are from the workshop session. They are included as evidence of the steps performed.

### Screenshot 1 – EC2 project directory and Dockerfile versions

![EC2 project directory](screenshots/01-ec2-project-directory-and-dockerfile.jpg)

### Screenshot 2 – Docker build command and base image download

![Docker build and image pull](screenshots/02-docker-build-command-and-image-pull.jpg)

### Screenshot 3 – Dockerfile edited using Nano

![Dockerfile in Nano](screenshots/03-dockerfile-in-nano-editor.jpg)

### Screenshot 4 – Maven build and test output

![Maven build and tests](screenshots/04-maven-build-and-test-output.jpg)

### Screenshot 5 – Docker images and Spring Boot startup

![Docker images and application startup](screenshots/05-docker-image-list-and-application-startup.jpg)

### Screenshot 6 – Successful Docker image build and container logs

![Docker build success](screenshots/06-docker-build-success-and-container-logs.jpg)

### Screenshot 7 – Container inspection and shutdown output

![Container inspection](screenshots/07-container-inspection-and-shutdown.jpg)

## 12. Key takeaways

- A Dockerfile defines the steps required to build a Docker image.
- `FROM` selects the base image.
- `LABEL` adds image metadata.
- `WORKDIR` sets the working directory.
- `COPY` transfers files into the image.
- `RUN` executes build-time commands.
- `EXPOSE` documents the application port.
- `ENTRYPOINT` defines the command that starts the application.
- `docker build` creates an image.
- `docker images` lists available images.
- `docker run` creates and starts a container.
- `docker ps` checks running containers.
- Port mapping makes a container service reachable through the host port.

## 13. Conclusion

Day 11 provided practical experience with Dockerfile-based application packaging. I learned why Dockerfiles are useful, understood the purpose of the major Dockerfile instructions, and followed the process of preparing a Java Spring Boot application, building a custom Docker image and running it as a container on an AWS EC2 instance.

The workshop practical helped me understand how Maven packaging, Docker image creation, container execution, port mapping and application logs work together in an application deployment workflow.

---

**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Day:** 11  
**Practical project:** `workshop_app`  
**Docker image:** `workshop-app:v2`  
**Application port:** `8081`
