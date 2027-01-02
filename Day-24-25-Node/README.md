# Day 24 – Parameterized Jenkins Pipeline and Post Actions & Day 25 - Node.js and Nexus Repository Manager
 

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Parameterized Jenkins Pipeline and Post Actions

---
# Part - A
# Day 24 – Parameterized Jenkins Pipeline and Post Actions
## 1. Introduction

Jenkins is an open-source automation server used to implement Continuous Integration and Continuous Delivery (CI/CD).

In this practical, I learned how to create a **Parameterized Jenkins Pipeline** and configure **Post Actions** to automate application building, testing, Docker image creation, deployment, and cleanup.

A parameterized pipeline allows users to provide values when starting a build. Instead of manually changing the Jenkinsfile every time, we can pass parameters such as the Docker image name and image tag.

The Jenkins `post` block executes specific actions after the pipeline finishes. It can display success or failure messages and perform cleanup operations.

## 2. Objectives

- Understand parameterized Jenkins pipelines.
- Configure Jenkins build parameters.
- Create a Jenkinsfile using declarative pipeline syntax.
- Automate Git checkout, testing, and Maven build.
- Build and deploy a Docker image.
- Configure Docker Hub authentication using Jenkins credentials.
- Understand Jenkins `post` actions.
- Handle pipeline failures and Docker container conflicts.
- Verify successful deployment and application availability.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Jenkins | CI/CD automation |
| AWS EC2 | Hosting Jenkins |
| Ubuntu Linux | Operating system |
| Git and GitHub | Source code management |
| Java JDK | Java application execution |
| Maven | Build and test automation |
| Docker | Containerization |
| Docker Hub | Docker image repository |
| SSH | Remote server connection |

---

## 4. Understanding a Parameterized Jenkins Pipeline

A parameterized pipeline accepts user-defined inputs before a build starts.

For this practical, two parameters are used:

1. `ImageName` – Specifies the Docker image name.
2. `ImageTag` – Specifies the version or tag of the Docker image.

Example:

```groovy
parameters {
    string(
        name: 'ImageName',
        defaultValue: 'workshop_app',
        description: 'Enter Docker image name'
    )

    string(
        name: 'ImageTag',
        defaultValue: '1.0',
        description: 'Enter Docker image tag'
    )
}
```

When the user selects **Build with Parameters**, Jenkins displays these input fields.

The entered values are accessed using:

```groovy
params.ImageName
params.ImageTag
```

### Screenshot 1 – Jenkins Master EC2 Instance

The first screenshot shows the AWS EC2 instance used for the Jenkins master server.

The EC2 instance provides the virtual machine environment where Jenkins is installed and configured.

**Steps:**

1. Open the AWS Management Console.
2. Navigate to the EC2 service.
3. Open the Instances section.
4. Identify the Jenkins master instance.
5. Verify that the instance is running.
6. Check the instance's public IP or public DNS when connecting remotely.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/627f896f-dc94-4e1d-996a-85e1c0e7a447" />

### Screenshot 2 – Connect to the EC2 Instance

SSH is used to connect to the Ubuntu EC2 instance from the Mac Terminal.

**Steps:**

1. Open Terminal on the Mac.
2. Navigate to the folder containing the `.pem` key.
3. Set the private key permission.
4. Connect to the Ubuntu instance using SSH.

```bash
cd ~/Downloads
chmod 400 Aws.pem
ssh -i "Aws.pem" ubuntu@YOUR_EC2_PUBLIC_DNS
```

Replace `YOUR_EC2_PUBLIC_DNS` with the public DNS of your own instance.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/9d9d2493-a75a-45ff-9fe3-66a91113f3c7" />

### Screenshot 3 – Verify the Server Hostname

After connecting to the EC2 instance, verify the hostname and operating system.

```bash
hostname
hostnamectl
whoami
```

These commands help confirm the connected server and current Linux user.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/727d3bed-17f3-4542-97fc-a7e930f3ad8d" />

### Screenshot 4 – Update Ubuntu Packages

Update the Ubuntu package information and install available updates.

```bash
sudo apt update
sudo apt upgrade -y
```

**Explanation:**

- `sudo` executes the command with administrator privileges.
- `apt update` refreshes package information.
- `apt upgrade -y` installs available package updates and automatically confirms the installation.

<img width="2688" height="1400" alt="image" src="https://github.com/user-attachments/assets/5419b33b-0bec-4ec9-83a5-b9d2b4d06598" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/ef2f1482-b3dc-4956-bfb0-a312d3d4f7bd" />

### Screenshot 5 – Install Java

Jenkins requires Java to run. Install the Java version supported by your Jenkins release.

```bash
sudo apt install fontconfig openjdk-21-jre -y
```

Verify the Java installation:

```bash
java -version
```

**Note:** Use the Java version supported by the Jenkins version installed on your server. If your lab uses JDK 25, configure that version consistently in Jenkins and on the agent.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/aa174370-11ef-4f65-909e-ce925b11a15c" />

### Screenshot 6 – Install Jenkins

Add the official Jenkins package repository and install Jenkins.

Follow the current official Jenkins Linux installation instructions for the supported Ubuntu release.

After configuring the repository, run:

```bash
sudo apt update
sudo apt install jenkins -y
```

Check the Jenkins service:

```bash
sudo systemctl status jenkins
```

If the service is not running, start it:

```bash
sudo systemctl enable --now jenkins
```

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/825ec31d-d9c1-4ecb-9546-15e7850a72dc" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/5a99ad32-60b4-4181-84a0-bdef7067cb33" />

### Screenshot 7 – Access the Jenkins Dashboard

Open a browser and access Jenkins using the EC2 public IP and Jenkins port.

```text
http://YOUR_EC2_PUBLIC_IP:8080
```

For the initial setup, Jenkins asks for an administrator password.

Retrieve it from the EC2 terminal:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the password into the Jenkins setup page and complete the initial configuration.

**Security:** Do not publish the administrator password or other credentials in screenshots or GitHub.

<img width="1532" height="986" alt="757628691-6cbad8d9-a609-4324-b908-ab40fd07cb24" src="https://github.com/user-attachments/assets/2f0c9be8-0494-4756-9d7f-2e774894c321" />

### Screenshot 8 – Jenkins Home Dashboard

After completing the initial setup and logging in, the Jenkins dashboard is displayed.

The dashboard provides access to:

- New Item
- Build History
- Manage Jenkins
- Credentials
- Nodes
- Pipeline jobs

<img width="1898" height="880" alt="757632685-d63d22c8-81f6-410d-bc80-92d0083fcf76" src="https://github.com/user-attachments/assets/fd2153cf-fa56-442d-b893-5c9fcf4ddf5d" />

---

## 5. Create a Parameterized Pipeline Job

### Screenshot 9 – Create a New Pipeline Job

**Steps:**

1. Open the Jenkins dashboard.
2. Click **New Item**.
3. Enter the job name `Internship-pipeline`.
4. Select **Pipeline**.
5. Click **OK**.

The Pipeline project type allows us to define the complete CI/CD workflow using a Jenkinsfile.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/18c60ac1-59b8-4657-9033-4bf89d87e459" />

### Screenshot 10 – Configure Pipeline Parameters

Open the job configuration page.

1. Find the General section.
2. Enable **This project is parameterized**.
3. Add a String Parameter.
4. Set the name to `ImageName`.
5. Enter `workshop_app` as the default value.
6. Add another String Parameter.
7. Set the name to `ImageTag`.
8. Enter `1.0` as the default value.
9. Save the configuration.

The parameters allow users to select the Docker image name and version before starting a build.

<img width="452" height="199" alt="image005" src="https://github.com/user-attachments/assets/1d9d4d32-70bf-4c16-95a9-49923cbeec62" />

### Screenshot 11 – Configure the Pipeline Section

Scroll to the Pipeline section in the job configuration.

Select the appropriate pipeline definition.

For this practical, the Pipeline Script option is used to enter the Jenkins declarative pipeline directly.

Click **Save** after entering the pipeline script.

<img width="452" height="210" alt="image014" src="https://github.com/user-attachments/assets/4b3cad9d-a663-4226-9ad1-61e74a6bc312" />

---

## 6. Jenkinsfile – Parameterized Pipeline

The Jenkinsfile defines the stages and instructions that Jenkins executes.

The following example includes:

1. Git Checkout
2. Test
3. Build
4. Docker Image
5. Docker Deploy
6. Docker Push
7. Post Actions

### Screenshot 12 – Write the Parameterized Jenkinsfile

<img width="933" height="490" alt="21" src="https://github.com/user-attachments/assets/8a9c6c08-b945-49b0-9aab-ae52521c9939" />

**Important:** Update the Git repository URL, Jenkins tool names, agent label, and Docker Hub credential ID to match your Jenkins configuration. Store Docker Hub credentials in Jenkins Credentials; never write passwords or tokens directly in the Jenkinsfile.

```groovy
pipeline {
    agent any

    tools {
        jdk 'jdk25'
        maven 'm3'
    }

    parameters {
        string(
            name: 'ImageName',
            defaultValue: 'workshop_app',
            description: 'Enter Docker image name'
        )

        string(
            name: 'ImageTag',
            defaultValue: '1.0',
            description: 'Enter Docker image tag'
        )
    }

    environment {
        DOCKER_IMAGE = "${params.ImageName}:${params.ImageTag}"
        DOCKER_CREDENTIALS = 'docker-cred'
        DOCKER_REPOSITORY = 'radhika0815'
        CONTAINER_NAME = 'workshop_app'
        APP_PORT = '8081'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out source code from GitHub'

                git branch: 'main',
                    url: 'https://github.com/radhikagiddalur-cell/workshop_app.git'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Maven tests'

                sh 'mvn clean test'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application'

                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Image') {
            steps {
                echo 'Building Docker image'

                sh '''
                    docker build \
                    -t "$ImageName:$ImageTag" .
                '''
            }
        }

        stage('Docker Deploy') {
            steps {
                echo 'Deploying Docker container'

                sh '''
                    docker rm -f "$CONTAINER_NAME" || true

                    docker run -d \
                    --restart unless-stopped \
                    --name "$CONTAINER_NAME" \
                    -p "$APP_PORT:8081" \
                    "$ImageName:$ImageTag"
                '''
            }
        }

        stage('Docker Push') {
            steps {
                echo 'Pushing Docker image to Docker Hub'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-cred',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker tag \
                        "$ImageName:$ImageTag" \
                        "$DOCKER_USER/$ImageName:$ImageTag"

                        docker push \
                        "$DOCKER_USER/$ImageName:$ImageTag"

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
            echo 'Application deployment and Docker push completed.'
        }

        failure {
            echo 'Pipeline execution failed.'
            echo 'Check the Console Output for error details.'
        }

        always {
            echo 'Pipeline execution has finished.'
        }
    }
}
```

**Important configuration notes:**

- The `jdk25` and `m3` names must match the names configured under Jenkins Global Tool Configuration.
- The Docker credential ID `docker-cred` must exist in Jenkins Credentials and contain the Docker Hub username and access token.
- The example assumes the application listens on container port `8081`. Change this if your application uses a different port.
- The `docker rm -f` command removes the container with the configured name before deployment. Use a unique container name or verify that the existing container is safe to replace.
- The Jenkins agent must have Docker installed and permission to run Docker commands.
- If your Jenkins agent is a separate node, verify that the Docker commands execute on the correct agent.


### Screenshot 13 – Save the Pipeline Configuration

After entering the Jenkinsfile:

1. Review the pipeline syntax.
2. Verify the parameter names.
3. Verify the GitHub repository URL.
4. Verify the Docker credential ID.
5. Click **Save**.

The pipeline job is now configured.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/c78c84a4-7aac-433a-832f-f4dc55797b23" />

---

## 7. Execute the Pipeline and Troubleshoot

### Screenshot 14 – Open the Pipeline Job

Return to the Jenkins dashboard.

1. Open `Internship-pipeline`.
2. Verify that the job is available.
3. Check the Build History section.
4. Select **Build with Parameters**.

<img width="1470" height="956" alt="Screenshot 2026-12-27 at 9 55 42 AM" src="https://github.com/user-attachments/assets/cb14ba04-0364-4238-b2d8-cd576ce72d67" />

### Screenshot 15 – Build with Parameters

The Build with Parameters page displays the parameters defined in the Jenkinsfile.

Example values:

| Parameter | Value |
|---|---|
| ImageName | workshop_app |
| ImageTag | 1.0 |

Enter the required values and click **Build**.

Jenkins uses these values during the Docker image creation and deployment stages.

<img width="1470" height="956" alt="Screenshot 2026-12-27 at 10 08 21 AM" src="https://github.com/user-attachments/assets/cf52e0f0-04cf-4b05-8240-98ef26a38b83" />


### Screenshot 16 – Monitor the Pipeline Build

After starting the build:

1. Open the build number.
2. Check the stage view.
3. Observe the execution of each stage.
4. Open Console Output to view detailed logs.

The pipeline executes the stages in the order defined in the Jenkinsfile.

<img width="1470" height="956" alt="Screenshot 2026-12-27 at 8 05 42 PM" src="https://github.com/user-attachments/assets/4d2f0589-6548-40e0-8f37-3c1f082d03fc" />

### Screenshot 17 – Git Checkout Stage

The Git Checkout stage downloads the source code from the configured GitHub repository.

The command used by Jenkins is equivalent to:

```bash
git clone https://github.com/radhikagiddalur-cell/workshop_app.git
```

Jenkins checks out the configured branch, which is `main` in this example.

<img width="1470" height="956" alt="Screenshot 2026-12-27 at 10 52 25 AM" src="https://github.com/user-attachments/assets/ff624ab3-2a20-42cf-98fc-58e0fb85c218" />

### Screenshot 18 – Test Stage

The Test stage executes Maven tests.

```bash
mvn clean test
```

Maven compiles the test code and runs the available test cases.

If the tests fail, Jenkins marks the stage as failed and normally stops the remaining stages.

<img width="1470" height="956" alt="Screenshot 2026-12-27 at 9 43 14 AM" src="https://github.com/user-attachments/assets/550ae12e-6d0e-4f6e-87b0-551ab0e4a15f" />

### Screenshot 19 – Build Stage

The Build stage packages the Java application.

```bash
mvn clean package -DskipTests
```

The generated JAR file is generally available in the `target` directory.

This artifact is used to build the Docker image.


### Screenshot 20 – Docker Image Stage

The Docker Image stage builds an image using the project's Dockerfile.

Example:

```bash
docker build -t workshop_app:1.0 .
```

The image contains the application and the environment required to run it.

Verify the image:

```bash
docker images
```


### Screenshot 21 – Docker Deploy Stage

The Docker Deploy stage runs the image as a container.

Example:

```bash
docker run -d \
  --restart unless-stopped \
  --name workshop_app \
  -p 8081:8081 \
  workshop_app:1.0
```

Verify the running container:

```bash
docker ps
```

The application is exposed through the configured host port.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/750769a9-b8e5-4889-a7f3-f0e6df88c88d" />

### Screenshot 22 – Docker Container Conflict

During deployment, a container-name conflict may occur if a container with the same name already exists.

Example error:

```text
Conflict. The container name is already in use.
```

**Reason:**

Docker does not allow two containers to use the same container name at the same time.

**Troubleshooting steps:**

1. Connect to the Jenkins agent where the Docker command runs.
2. List all containers.

```bash
docker ps -a
```

3. Check the container name and status.
4. If the old container belongs to this deployment and is safe to replace, remove it.

```bash
docker rm -f workshop_app
```

5. Run the pipeline again.

**Note:** Do not remove a container until you verify that it is the intended old deployment. The cleanup command in the sample Jenkinsfile handles this name conflict automatically.
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/b92479a7-01a3-41c9-a2aa-2d40f9db2124" />


### Screenshot 23 – Verify the Docker Container on the Agent

After troubleshooting, verify the container on the Jenkins agent.

```bash
docker ps -a
```

Check the container logs if necessary:

```bash
docker logs workshop_app
```

Check whether the application is responding:

```bash
curl -I http://localhost:8081
```

If the application uses a different endpoint, test the appropriate application URL.

<img width="1470" height="956" alt="Screenshot 2026-12-27 at 9 07 39 AM" src="https://github.com/user-attachments/assets/c47b0a37-e8e0-46a7-be4b-b59f293be471" />

---

## 8. Successful Pipeline Execution

### Screenshot 24 – Run Build with Parameters Again

Return to the Jenkins pipeline job.

1. Click **Build with Parameters**.
2. Enter the required image name.
3. Enter the image tag.
4. Click **Build**.
5. Open the newly created build number.

For example:

```text
ImageName: workshop_app
ImageTag: 1.0
```

<img width="1470" height="743" alt="Screenshot 2026-12-27 at 12 06 26 PM" src="https://github.com/user-attachments/assets/6c48bcfa-2db9-44b5-9ddc-6c0bed248310" />

### Screenshot 25 – Verify Successful Pipeline Stages

Monitor the new pipeline execution.

The following stages should complete successfully:

- Git Checkout
- Test
- Build
- Docker Image
- Docker Deploy
- Docker Push

A green stage indicates successful execution.


### Screenshot 26 – Verify Console Output

Open the Console Output of the successful build.

Check the messages related to:

- Git checkout completion.
- Maven test execution.
- Maven package creation.
- Docker image creation.
- Docker container deployment.
- Docker Hub image push.
- Post-action execution.

The final build status should show **Finished: SUCCESS**.


---

## 9. Jenkins Post Actions

The `post` block is used to execute actions after the pipeline has completed.

It can be configured inside a declarative Jenkins pipeline.

### Main Post Conditions

| Post condition | Purpose |
|---|---|
| `success` | Executes when the pipeline succeeds |
| `failure` | Executes when the pipeline fails |
| `always` | Executes regardless of the pipeline result |
| `unstable` | Executes when the pipeline is marked unstable |
| `changed` | Executes when the pipeline result changes from the previous build |

Example:

```groovy
post {
    success {
        echo 'Pipeline completed successfully!'
    }

    failure {
        echo 'Pipeline failed. Check the logs.'
    }

    always {
        echo 'Pipeline execution finished.'
    }
}
```

**Explanation:**

- `success` displays a success message after a successful pipeline.
- `failure` displays a failure message when a stage fails.
- `always` runs after the pipeline finishes, whether it succeeds or fails.

### Screenshot 27 – Verify Post Success Action

When all stages complete successfully, the `success` section executes.

The Console Output displays the success message.

Example:

```text
Pipeline completed successfully!
Application deployment and Docker push completed.
```



### Screenshot 28 – Verify Post Failure Action

If a pipeline stage fails, the `failure` section executes.

The Console Output displays the failure message.

Example:

```text
Pipeline execution failed.
Check the Console Output for error details.
```

This helps identify unsuccessful builds and makes troubleshooting easier.


### Screenshot 29 – Verify Post Always Action

The `always` condition executes after the pipeline finishes, regardless of whether the build was successful or failed.

Example:

```text
Pipeline execution has finished.
```

This section is useful for final messages and cleanup operations.

<img width="1470" height="956" alt="Screenshot 2026-12-27 at 11 09 42 AM" src="https://github.com/user-attachments/assets/9c2863c7-689c-4a63-a794-f4f367b9e755" />

---

## 10. Final Application and Docker Hub Verification

### Screenshot 30 – Verify Application and Docker Hub Image

After successful pipeline execution, verify the application and the Docker image.

**Application verification:**

1. Open a browser.
2. Enter the public IP or DNS of the server where the application is deployed.
3. Add the configured application port.

Example:

```text
http://YOUR_SERVER_PUBLIC_IP:8081
```

If the application is deployed on a separate Jenkins agent, use that agent's reachable address instead of the Jenkins master address.

**Docker image verification:**

Run the following command on the Docker host:

```bash
docker images
```

Check the Docker Hub repository for the pushed image and tag.

The expected image format is:

```text
DOCKERHUB_USERNAME/workshop_app:1.0
```

Open Docker Hub and verify that the repository contains the expected image tag.

<img width="1470" height="956" alt="Screenshot 2026-12-27 at 10 49 20 AM" src="https://github.com/user-attachments/assets/f660350d-0a7d-4e79-9694-8a156957da55" />

---

## 11. Result

Successfully created and configured a parameterized Jenkins pipeline.

The pipeline accepts Docker image name and tag as input parameters and automates the following operations:

1. GitHub source code checkout.
2. Maven testing.
3. Maven application build.
4. Docker image creation.
5. Docker container deployment.
6. Docker image push to Docker Hub.
7. Jenkins post-action execution.

I also learned how to identify and troubleshoot Docker container-name conflicts and verify successful pipeline execution through Jenkins Console Output.

## 12. Key Learnings

- Understood the purpose of Jenkins build parameters.
- Learned how to use `params` in a Jenkinsfile.
- Practiced declarative pipeline syntax.
- Automated application testing and packaging with Maven.
- Built and deployed Docker containers through Jenkins.
- Learned to store Docker Hub credentials securely in Jenkins.
- Understood the `success`, `failure`, and `always` post conditions.
- Learned how to troubleshoot pipeline failures.
- Verified Docker images and application deployment.

## 13. Conclusion

This practical helped me understand how parameterized Jenkins pipelines make CI/CD automation more flexible and reusable.

By using build parameters, the same pipeline can build different image names and versions without modifying the Jenkinsfile for every build.

The Jenkins `post` block also helps manage pipeline completion, display build status, and perform final actions. Overall, this practical improved my understanding of Jenkins automation, Docker integration, and CI/CD deployment workflows.

---

**End of Day 24**


# Part - B
# Day 25 – Node.js and Nexus Repository Manager

**Name:** Giddalur Radhika  
**ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Node.js and Nexus Repository Manager

---

## Introduction

This practical covers two important tools used in application development and DevSecOps:

1. **Node.js** – a JavaScript runtime that allows JavaScript code to run outside a web browser. It is commonly used to build backend services, APIs, command-line tools, and automation scripts.
2. **Nexus Repository Manager** – a repository management platform used to store, organize, and distribute application packages and build artifacts. It can host private packages and proxy packages from public registries.

Node.js helps developers create and run applications, while Nexus helps teams manage and share the packages produced during development. In this practical, Node.js is installed on an Ubuntu machine, a small Node.js application is created and tested, and an npm package is configured for publishing to a Nexus npm hosted repository.

## 1. What is Node.js?

Node.js is an open-source, cross-platform JavaScript runtime built on the V8 JavaScript engine. It provides an environment for running JavaScript on a server or local machine without requiring a browser.

Node.js uses an event-driven, non-blocking I/O model. This makes it suitable for applications that handle many network requests and input/output operations.

### Key Features of Node.js

- **JavaScript runtime:** Runs JavaScript outside a web browser.
- **Asynchronous operations:** Supports non-blocking input/output operations.
- **NPM:** Includes npm, a package manager used to install and manage JavaScript packages.
- **Cross-platform:** Runs on Linux, Windows, and macOS.
- **Large ecosystem:** Provides access to many reusable open-source packages.
- **Suitable for APIs:** Commonly used to build backend applications and REST APIs.

## 2. What is Nexus Repository Manager?

Nexus Repository Manager is a repository management tool developed by Sonatype. It stores and manages software components such as npm packages, Maven artifacts, Docker images, and other supported package formats.

For Node.js projects, Nexus can be configured with npm repositories.

### Types of Nexus Repositories

- **Hosted repository:** Stores packages published by your organization. For example, an npm hosted repository can store an internal Node.js package.
- **Proxy repository:** Caches packages from a remote registry such as the public npm registry.
- **Group repository:** Combines hosted and proxy repositories behind one URL, making it easier for developers to download packages from a single endpoint.

### Key Benefits of Nexus

- Centralized storage for packages and build artifacts.
- Private package hosting for internal projects.
- Proxy caching for remote packages.
- Controlled access through user permissions.
- Reusable and traceable dependencies across projects.
- Integration with CI/CD tools such as Jenkins.

## 3. Objective of the Practical

- Install Node.js and npm on an Ubuntu machine.
- Verify the installed versions.
- Create a basic Node.js application.
- Run and test the application.
- Understand npm package configuration.
- Access Nexus Repository Manager.
- Create or identify npm hosted, proxy, and group repositories.
- Configure npm to use Nexus.
- Publish a sample package to the Nexus hosted repository.
- Verify that the package is available in Nexus.

---

# Practical Implementation – Day 24: Node.js
<img width="452" height="211" alt="image003" src="https://github.com/user-attachments/assets/1e84d733-6592-4800-9295-f42639af2fd0" />

<img width="452" height="225" alt="image009" src="https://github.com/user-attachments/assets/8c09616c-3e49-4036-9d7f-7dc14fb9792c" />
<img width="451" height="217" alt="image011" src="https://github.com/user-attachments/assets/24a9daa0-2dfb-4860-bc43-eed6042b66ba" />

## Prerequisites

Before starting, make sure you have:

- An Ubuntu Linux machine or an Ubuntu EC2 instance.
- SSH access to the machine.
- A user account with `sudo` privileges.
- Internet access to download Node.js packages.
- A terminal application such as Windows Terminal, PuTTY, or the terminal in VS Code.

> **Note:** The commands below use Ubuntu/Debian package tools. The exact Node.js version available through the default operating-system repository can vary. For a consistent modern version, use an approved NodeSource setup or the Node.js version manager already prescribed by your organization. Do not mix installation methods without a reason.

## Step 1: Connect to the Ubuntu Machine

1. Open your terminal application.
2. Connect to the Ubuntu server using SSH.
3. If you are using an EC2 instance, open the EC2 console and identify its public IP address or DNS name.
4. Confirm that the EC2 security group allows SSH from your trusted IP address.
5. Use the correct private key and default username for your image. For many Ubuntu EC2 images, the username is `ubuntu`.

Example:

```bash
ssh -i /path/to/your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

6. If the connection is successful, the terminal displays the remote machine prompt.
7. Confirm the current user and operating system:

```bash
whoami
cat /etc/os-release
```

**Screenshot 1 – SSH connection to Ubuntu machine**

Save your screenshot as:

`Day24_25_files/01-ssh-ubuntu.png`

## Step 2: Update the Package Index

1. Before installing software, update the package index.
2. Run:

```bash
sudo apt update
```

3. Wait for the command to finish.
4. If package updates are required, you may run:

```bash
sudo apt upgrade -y
```

5. Check that the command completes without repository or network errors.

**Screenshot 2 – Ubuntu package update**

`![Ubuntu package update](Day24_25_files/02-apt-update.png)`

## Step 3: Install Node.js and npm

Choose one installation method approved for your environment.

### Option A: Install from the Ubuntu repository

```bash
sudo apt install -y nodejs npm
```

This is the simplest method, but the version may not be the latest supported Node.js release.

### Option B: Install a current LTS release using NodeSource

If your organization permits NodeSource, follow its current official installation instructions for the required LTS release. The setup command changes over time, so use the current instructions from the official NodeSource documentation rather than an old copied command.

After installation, check the versions:

```bash
node --version
npm --version
```

6. Confirm that both commands return version numbers.
7. If the terminal reports `command not found`, review the installation output and PATH configuration.

**Screenshot 3 – Node.js and npm installation**

`![Node and npm installation](Day24_25_files/03-node-npm-install.png)`

## Step 4: Create a Project Directory

1. Create a directory for the Node.js practical.
2. Move into the directory.
3. Confirm the current working directory.

```bash
mkdir -p ~/day24-node-app
cd ~/day24-node-app
pwd
```

4. The `pwd` command should show the project directory.
5. Keep the source files for this practical inside this folder.

**Screenshot 4 – Node.js project directory**

`![Project directory](Day24_25_files/04-project-directory.png)`

## Step 5: Initialize the Node.js Project

1. Run the npm initialization command:

```bash
npm init -y
```

2. npm creates a `package.json` file in the project directory.
3. The `package.json` file stores project details, scripts, dependencies, and package metadata.
4. Display the file contents:

```bash
cat package.json
```

5. Review fields such as `name`, `version`, `description`, and `scripts`.

**Screenshot 5 – npm init and package.json**

`![Package JSON](Day24_25_files/05-package-json.png)`

## Step 6: Create a Basic Node.js Application

1. Create a file named `app.js`:

```bash
nano app.js
```

2. Enter the following code:

```javascript
const http = require("http");

const hostname = "0.0.0.0";
const port = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader("Content-Type", "text/plain");
  res.end("Hello from Node.js application!\n");
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

3. Save the file and exit the editor.
4. The application creates a simple HTTP server.
5. It listens on port `3000` unless another port is supplied through the `PORT` environment variable.
6. When a request reaches the server, it responds with a short message.

**Screenshot 6 – Node.js application source code**

`![Node application code](Day24_25_files/06-app-code.png)`

## Step 7: Run the Node.js Application

1. From the project directory, run:

```bash
node app.js
```

2. The terminal should display a message that the server is running.
3. Keep this terminal session open while testing the application.
4. Open a second terminal session and connect to the same machine, or use a local request from the same machine.
5. Test the application with:

```bash
curl http://127.0.0.1:3000
```

6. The expected response is:

```text
Hello from Node.js application!
```

7. If you want to access the app from another machine, configure the appropriate inbound network rule for port `3000` only from a trusted source. Do not expose development services publicly without a security requirement.
8. Stop the application with `Ctrl + C` when testing is complete.

**Screenshot 7 – Node.js server running**

`![Node server running](Day24_25_files/07-node-server-running.png)`

## Step 8: Verify the Application Response

1. Run the `curl` command again while the server is running.
2. Confirm that the expected message is returned.
3. If the request fails, verify that the Node process is still running and that the request uses the correct port.
4. Check whether another process is already using port `3000`.

Useful command:

```bash
ss -ltnp | grep 3000
```

**Screenshot 8 – Successful Node.js response**

`![Node response](Day24_25_files/08-node-response.png)`

---

# Practical Implementation – Day 25: Nexus Repository Manager

## Prerequisites

- Nexus Repository Manager is installed and running, or you have access to an existing Nexus server.
- You know the Nexus server URL and port provided by your instructor or administrator.
- Your account has permission to browse repositories and, for the publishing section, permission to create or upload npm packages.
- Node.js and npm are installed on the machine used for the practical.

> **Important:** Nexus screens and menu names vary between versions. Repository creation may require an administrator account. Do not use an administrator account for normal package publishing if a limited-purpose account can be created.

## Step 9: Open Nexus Repository Manager

1. Open a web browser.
2. Enter the Nexus Repository Manager URL supplied for your environment.
3. A common default URL format is:

```text
http://<NEXUS-SERVER-IP>:8081
```

4. Replace the placeholder with the actual server IP address or DNS name.
5. Press Enter to open the Nexus login page.
6. Sign in using the credentials supplied by your administrator or created during installation.
7. After successful login, the Nexus dashboard is displayed.
8. Locate the navigation options for repositories and administration.

**Screenshot 9 – Nexus Repository Manager dashboard**

`![Nexus dashboard](Day24_25_files/09-nexus-dashboard.png)`

## Step 10: Open the Repository List

1. From the Nexus navigation panel, open **Browse** to view available repositories.
2. If you have administrative permission and need to create repositories, open **Server administration and configuration** and then **Repositories**.
3. Review the repositories already configured.
4. Identify the repository formats and names.
5. For this practical, you need an npm hosted repository for publishing and an npm proxy or group repository for package consumption.

**Screenshot 10 – Nexus repository list**

`![Nexus repositories](Day24_25_files/10-nexus-repository-list.png)`

## Step 11: Create an npm Hosted Repository

1. Open **Repositories** in the Nexus administration area.
2. Click **Create repository**.
3. Select the **npm (hosted)** recipe.
4. Enter a clear repository name, for example:

```text
npm-hosted
```

5. Review the deployment policy. For a learning practical, use the policy approved by your instructor. A policy that permits redeployment may be convenient for repeated practice, but production repositories commonly use immutable release versions.
6. Review the remaining settings and keep the approved defaults unless your environment requires changes.
7. Click **Create repository**.
8. Confirm that `npm-hosted` appears in the repository list.

**Screenshot 11 – npm hosted repository creation**

`![npm hosted setup](Day24_25_files/11-npm-hosted-create.png)`

## Step 12: Create or Identify an npm Proxy Repository

1. In the repository administration page, click **Create repository** if a proxy repository does not already exist.
2. Select **npm (proxy)**.
3. Enter a repository name, for example:

```text
npm-proxy
```

4. Set the remote storage URL to the public npm registry:

```text
https://registry.npmjs.org
```

5. Review the cache and negative-cache settings. Keep the defaults unless your administrator has provided different values.
6. Click **Create repository**.
7. If an npm proxy repository already exists, note its name and URL instead of creating a duplicate.

**Screenshot 12 – npm proxy repository**

`![npm proxy repository](Day24_25_files/12-npm-proxy.png)`

## Step 13: Create or Identify an npm Group Repository

1. Open the repository creation page.
2. Select **npm (group)** if your environment requires a combined npm endpoint.
3. Enter a name such as:

```text
npm-group
```

4. Add the npm hosted and npm proxy repositories as group members.
5. Arrange the members according to the repository policy provided by your administrator.
6. Save the group repository.
7. If a group repository already exists, use its URL rather than creating another one.

A group repository can provide one endpoint for downloading packages from both the internal hosted repository and the remote proxy repository.

**Screenshot 13 – npm group repository configuration**

`![npm group repository](Day24_25_files/13-npm-group.png)`

## Step 14: Copy the npm Repository URLs

1. Return to the Nexus repository list.
2. Open the details for the npm hosted repository.
3. Copy its URL. This URL is used to publish the package.
4. Open the npm group repository details and copy its URL. This URL can be used to install packages.
5. Keep the URLs available for the npm configuration steps.
6. Use the exact URLs displayed by your Nexus server. Do not assume that every Nexus installation uses the same path or port.

Example URL patterns (replace these with your actual Nexus URLs):

```text
Hosted: http://<NEXUS-SERVER-IP>:8081/repository/npm-hosted/
Group:  http://<NEXUS-SERVER-IP>:8081/repository/npm-group/
```

**Screenshot 14 – Hosted and group repository URLs**

`![Nexus npm URLs](Day24_25_files/14-npm-repository-urls.png)`

## Step 15: Configure npm to Use Nexus for Package Downloads

1. Return to the Ubuntu terminal.
2. Move to your Node.js project directory:

```bash
cd ~/day24-node-app
```

3. Configure npm to use the Nexus group repository URL. Replace the URL with the actual group URL copied from Nexus:

```bash
npm config set registry http://<NEXUS-SERVER-IP>:8081/repository/npm-group/
```

4. Verify the configured registry:

```bash
npm config get registry
```

5. The output should show your Nexus group repository URL.
6. Test access to the registry:

```bash
npm ping
```

7. If authentication is required, configure an npm access token or credentials using the method supported by your Nexus version and organization. Avoid putting passwords directly in command history or committing credential files to Git.
8. If your Nexus server uses HTTPS with a trusted certificate, use the HTTPS repository URL.

**Screenshot 15 – npm registry configured to Nexus**

`![npm registry configuration](Day24_25_files/15-npm-registry-config.png)`

## Step 16: Install a Package Through Nexus

1. Make sure the npm registry is set to the Nexus group repository.
2. Install a small public package for testing. For example:

```bash
npm install is-number
```

3. npm requests the package from the configured Nexus group repository.
4. Nexus serves the package from its hosted/proxy configuration. If it is not already cached, the proxy can retrieve it from the remote npm registry.
5. After installation, inspect the project files:

```bash
ls
cat package.json
```

6. The package should appear in the dependencies section of `package.json`, and npm should create or update `package-lock.json`.
7. If installation fails, check the repository URL, network access, repository status, and authentication settings.

**Screenshot 16 – npm package installed through Nexus**

`![Package install through Nexus](Day24_25_files/16-npm-package-install.png)`

## Step 17: Prepare a Package for Publishing

1. Create a simple package folder:

```bash
mkdir -p ~/day25-npm-package
cd ~/day25-npm-package
```

2. Initialize the package:

```bash
npm init -y
```

3. Open `package.json`:

```bash
nano package.json
```

4. Update the package metadata. Use a unique package name that is not already present in your Nexus repository. For example:

```json
{
  "name": "radhika-day25-demo-package",
  "version": "1.0.0",
  "description": "Sample npm package for Nexus practical",
  "main": "index.js",
  "scripts": {
    "test": "node index.js"
  },
  "author": "Giddalur Radhika",
  "license": "ISC"
}
```

5. Save the file.
6. Create `index.js`:

```bash
nano index.js
```

7. Add a simple function:

```javascript
function greet(name) {
  return `Hello, ${name}! Welcome to the Node and Nexus practical.`;
}

console.log(greet("Radhika"));

module.exports = greet;
```

8. Save the file.
9. Run the package locally:

```bash
node index.js
```

10. Confirm that the greeting message is displayed.

**Screenshot 17 – Sample npm package files**

`![Sample npm package](Day24_25_files/17-npm-package-files.png)`

## Step 18: Configure npm Authentication for Nexus

1. Confirm the npm hosted repository URL.
2. Use a Nexus user account that has permission to publish to the npm hosted repository.
3. Sign in using the npm authentication method supported by your Nexus version. The exact command and token workflow can differ between Nexus versions and security configurations.
4. If your administrator has provided an npm-compatible login workflow, use that workflow with the hosted repository URL.
5. Do not paste a real password or access token into this README, a screenshot, a public repository, or a shared terminal recording.
6. If npm creates a local `.npmrc` file containing credentials, ensure it is excluded from Git.

Example `.gitignore` entries:

```gitignore
node_modules/
.npmrc
.env
```

7. Confirm that authentication succeeds before attempting to publish.

**Screenshot 18 – npm authentication with Nexus**

`![Nexus npm authentication](Day24_25_files/18-npm-authentication.png)`

## Step 19: Publish the npm Package to Nexus

1. Move to the package directory:

```bash
cd ~/day25-npm-package
```

2. Confirm the package name and version:

```bash
npm pkg get name version
```

3. Publish to the Nexus npm hosted repository. Replace the URL with the exact hosted repository URL:

```bash
npm publish --registry=http://<NEXUS-SERVER-IP>:8081/repository/npm-hosted/
```

4. If your Nexus configuration requires a different authentication or publish workflow, follow the instructions for your Nexus version.
5. Wait for npm to report that the package was published.
6. If publishing fails, check the package name, version, credentials, deployment policy, and user permissions.
7. npm package versions are normally immutable in release repositories. If you need to publish an updated package, increase the version in `package.json` before publishing again.

**Screenshot 19 – npm publish command and success output**

`![npm publish](Day24_25_files/19-npm-publish.png)`

## Step 20: Verify the Package in Nexus

1. Open the Nexus Repository Manager in your browser.
2. Select **Browse**.
3. Open the npm hosted repository.
4. Search for the package name used in `package.json`.
5. Open the package entry and verify that the expected version is present.
6. Confirm that the uploaded package metadata and files are visible.
7. This confirms that the package was published to the Nexus hosted repository.

**Screenshot 20 – Published npm package in Nexus**

`![Published package in Nexus](Day24_25_files/20-package-in-nexus.png)`

## Step 21: Verify Package Installation from Nexus

1. Create a separate test directory:

```bash
mkdir -p ~/day25-install-test
cd ~/day25-install-test
npm init -y
```

2. Install the package from the Nexus hosted repository:

```bash
npm install radhika-day25-demo-package \
  --registry=http://<NEXUS-SERVER-IP>:8081/repository/npm-hosted/
```

3. Replace the package name and URL with the actual values used in your practical.
4. Confirm that npm reports a successful installation.
5. List the installed dependency:

```bash
npm list --depth=0
```

6. This verifies that the package can be retrieved from Nexus.

**Screenshot 21 – Package installed from Nexus**

`![Package installed from Nexus](Day24_25_files/21-package-install-from-nexus.png)`

---

## Verification Checklist

###  Node.js

- [ ] Connected to the Ubuntu machine using SSH.
- [ ] Updated the package index.
- [ ] Installed Node.js and npm.
- [ ] Verified Node.js and npm versions.
- [ ] Created a Node.js project directory.
- [ ] Initialized the project using `npm init`.
- [ ] Created the `app.js` application.
- [ ] Started the Node.js server.
- [ ] Tested the server response successfully.

###  Nexus Repository Manager

- [ ] Opened and signed in to Nexus Repository Manager.
- [ ] Reviewed the repository list.
- [ ] Created or identified an npm hosted repository.
- [ ] Created or identified an npm proxy repository.
- [ ] Created or identified an npm group repository.
- [ ] Copied the correct repository URLs.
- [ ] Configured npm to use the Nexus group repository.
- [ ] Installed a package through Nexus.
- [ ] Created a sample npm package.
- [ ] Configured authentication securely.
- [ ] Published the package to the npm hosted repository.
- [ ] Verified the package in Nexus.
- [ ] Installed the published package from Nexus.

## Security Best Practices

- Use SSH keys and restrict SSH access to trusted IP addresses.
- Use HTTPS for Nexus wherever possible.
- Create separate Nexus accounts with only the permissions required for each task.
- Do not use administrator credentials for routine package publishing.
- Never commit `.npmrc`, access tokens, passwords, or private keys to a Git repository.
- Add `node_modules/`, `.env`, and local credential files to `.gitignore`.
- Avoid exposing development ports publicly.
- Keep Node.js, npm, Nexus, and their dependencies updated according to organizational policy.
- Review repository permissions and deployment policies before publishing packages.

## Common Troubleshooting

| Problem | Possible reason | What to check |
|---|---|---|
| `node: command not found` | Node.js is not installed or is not in PATH | Recheck installation and run `which node` |
| `npm: command not found` | npm is missing or PATH is incorrect | Reinstall or configure npm according to the selected Node.js installation method |
| Node app cannot start | Port is already in use or code has an error | Check terminal output and run `ss -ltnp` |
| `npm ping` fails | Incorrect Nexus URL, network issue, or authentication | Check the repository URL, Nexus status, and access permissions |
| npm install returns 404 | Package is not available through the selected repository | Check proxy/group membership and package name |
| npm publish returns 401/403 | Authentication failed or user lacks deployment permission | Check credentials and Nexus privileges |
| npm publish rejects the version | That package version already exists or redeployment is blocked | Increase the package version and publish again |

## Conclusion

In this session, Node.js and npm were installed and verified on an Ubuntu machine. A basic Node.js HTTP application was created, executed, and tested to understand how JavaScript can run outside a browser.

In Day 25, Nexus Repository Manager was explored and configured for npm package management. Hosted, proxy, and group repository concepts were covered. npm was configured to communicate with Nexus, a sample package was published to the hosted repository, and the package was verified and installed. These practicals demonstrate how Node.js development can be combined with centralized artifact management in a DevSecOps workflow.

---

## Practical Screenshot Folder

Add your own practical screenshots manually to the `Day24_25_files` folder. The image paths in this README are placeholders. Use the filenames below, or change the image links in the README to match your own filenames.

```text
day-24-25-node-nexus/
├── README.md
└── Day24_25_files/
    ├── 01-ssh-ubuntu.png
    ├── 02-apt-update.png
    ├── 03-node-npm-install.png
    ├── 04-project-directory.png
    ├── 05-package-json.png
    ├── 06-app-code.png
    ├── 07-node-server-running.png
    ├── 08-node-response.png
    ├── 09-nexus-dashboard.png
    ├── 10-nexus-repository-list.png
    ├── 11-npm-hosted-create.png
    ├── 12-npm-proxy.png
    ├── 13-npm-group.png
    ├── 14-npm-repository-urls.png
    ├── 15-npm-registry-config.png
    ├── 16-npm-package-install.png
    ├── 17-npm-package-files.png
    ├── 18-npm-authentication.png
    ├── 19-npm-publish.png
    ├── 20-package-in-nexus.png
    └── 21-package-install-from-nexus.png
```

