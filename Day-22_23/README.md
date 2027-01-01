# Day 22 & 23 – Jenkins Node Configuration and Docker Push

**Name:** Giddalur Radhika  
**ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Jenkins Node & Docker Push

---

# Part A – Day 22: Jenkins Docker Push

## 1. Introduction

Jenkins is an open-source automation server used to automate software development activities such as building, testing and deploying applications.

Docker is a containerization platform that packages an application and its dependencies into a Docker image. Docker Hub is a cloud-based registry used to store and share Docker images.

In this practical session, I configured Docker Hub credentials in Jenkins, added a Docker Push stage to the Jenkins pipeline, executed the pipeline and verified the uploaded image in Docker Hub.

## 2. Objectives

- Understand Docker image publishing.
- Configure Docker Hub credentials in Jenkins.
- Add a Docker Push stage to a Jenkins pipeline.
- Build and tag Docker images.
- Push Docker images to Docker Hub.
- Verify the uploaded Docker image.
- Understand common Docker deployment errors.

## 3. Practical Implementation

### Step 1: Allocating an Elastic IP Address
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/815964ad-ee21-45f5-b4a2-c119b9b51ab4" />

I opened the AWS Management Console and navigated to the EC2 service.

I allocated an Elastic IP address to maintain a consistent public IPv4 address for the EC2 instance.

An Elastic IP address is a static public IPv4 address that can be associated with an EC2 instance. It helps maintain a consistent public address when an instance is stopped and started.

**Screenshot 01 – AWS EC2 dashboard**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e6db4678-f652-473f-b13c-4ee9be077700" />

**Screenshot 02 – Elastic IP allocation**

<img width="1470" height="956" alt="Screenshot 2026-12-25 at 8 08 51 PM" src="https://github.com/user-attachments/assets/b2ad2356-887f-4632-9272-4d71877a871f" />

**Screenshot 03 – Allocated Elastic IP address**

<img width="1470" height="956" alt="Screenshot 2026-12-25 at 8 09 16 PM" src="https://github.com/user-attachments/assets/1a05009f-0a59-48bc-83a7-f01778533ec2" />

**Screenshot 04 – Elastic IP association details**

<img width="1470" height="956" alt="Screenshot 2026-12-25 at 8 09 31 PM" src="https://github.com/user-attachments/assets/969020df-daa9-4c6d-b395-70eba0f89c6d" />

**Screenshot 05 – EC2 instance details**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/30fff44d-bcc2-4ff0-8cb7-116cfb173f8b" />

**Screenshot 06 – Elastic IP configuration verification**

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/7960790f-a693-42d5-b7dd-37476d0cbdd0" />

### Step 2: Checking Existing Docker Images

I connected to the EC2 instance and checked the Docker images available on the machine.

Command:

```bash
sudo docker images
```

An existing image named `workshop-app:v1` was available.

To remove the old image, I executed:

```bash
sudo docker rmi -f workshop-app:v1
```

I checked the image list again:

```bash
sudo docker images
```

This helped verify whether the old image had been removed.

**Screenshot 07 – Listing Docker images**

![Screenshot 07](./screenshots/screenshot-07.png)

### Step 3: Adding the Docker Push Stage in Jenkins

I opened the Jenkins dashboard and selected the existing pipeline job.

I edited the pipeline script and added a Docker Push stage.

The stage is responsible for:

1. Accessing the Docker Hub credentials stored in Jenkins.
2. Tagging the Docker image with the Docker Hub repository name.
3. Logging in securely.
4. Pushing the image to Docker Hub.
5. Logging out after the operation.

Example Docker Push stage:

```groovy
stage('Docker Push') {
    steps {
        script {
            docker.withRegistry(
                'https://index.docker.io/v1/',
                'docker-cred'
            ) {
                def image = docker.image(
                    'YOUR_DOCKERHUB_USERNAME/workshop-app:v1'
                )
                image.push()
            }
        }
    }
}
```

**Important:** This example uses the Jenkins Docker Pipeline plugin and assumes the Docker image has already been built and tagged with the same repository name. Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username.

**Screenshot 08 – Editing Jenkins pipeline**

![Screenshot 08](./screenshots/screenshot-08.png)

### Step 4: Opening Jenkins Credentials

To allow Jenkins to access Docker Hub, I opened:

**Manage Jenkins → Credentials**

Jenkins credentials provide a secure way to store authentication information required by pipeline jobs.

**Screenshot 09 – Manage Jenkins**

![Screenshot 09](./screenshots/screenshot-09.png)

**Screenshot 10 – Jenkins Credentials section**

![Screenshot 10](./screenshots/screenshot-10.png)

**Screenshot 11 – Credentials configuration page**

![Screenshot 11](./screenshots/screenshot-11.png)

### Step 5: Selecting the Credential Type

I selected **Username with password** in the Add Credentials window.

This credential type stores the Docker Hub username and password or access token together.

**Screenshot 12 – Selecting Username with password**

![Screenshot 12](./screenshots/screenshot-12.png)

### Step 6: Entering Docker Hub Credentials

I entered the Docker Hub authentication details.

The following configuration was used:

| Field | Value |
|---|---|
| Kind | Username with password |
| Username | Docker Hub username |
| Password | Docker Hub access token |
| ID | `docker-cred` |
| Description | `docker-credentials` |

For better security, a Docker Hub access token can be used instead of the account password.

The credential ID `docker-cred` is referenced by the Jenkins pipeline.

**Screenshot 13 – Entering Docker Hub credentials**

![Screenshot 13](./screenshots/screenshot-13.png)

### Step 7: Verifying Jenkins Credentials

After saving the credential, I returned to the Credentials page.

I checked whether the `docker-cred` credential was available in the credentials list.

The actual password or access token should never be displayed or stored in the README file.

**Screenshot 14 – Verifying Docker credentials**

![Screenshot 14](./screenshots/screenshot-14.png)

### Step 8: Identifying the Docker Deployment Error

I triggered the Jenkins pipeline using **Build Now**.

During execution, the Docker Deploy stage failed because the container name `workshop-app` was already in use.

Docker does not allow two existing containers to use the same container name.

I opened the Console Output to identify the error.

**Screenshot 15 – Jenkins pipeline build result**

![Screenshot 15](./screenshots/screenshot-15.png)

**Screenshot 16 – Docker deployment error in Console Output**

![Screenshot 16](./screenshots/screenshot-16.png)

**Screenshot 17 – Container name conflict**

![Screenshot 17](./screenshots/screenshot-17.png)

### Step 9: Updating Docker Pipeline Stages

I updated the Docker-related stages to handle the existing container and rebuild the application image.

Example:

```groovy
stage('Docker Image') {
    steps {
        sh '''
            docker build -t workshop-app:v1 .
        '''
    }
}

stage('Docker Deploy') {
    steps {
        sh '''
            docker rm -f workshop-app || true

            docker run -d \
                --restart unless-stopped \
                --name workshop-app \
                -p 8081:8081 \
                workshop-app:v1
        '''
    }
}
```

The deployment example assumes the application listens on port `8081` inside the container and that host port `8081` is available.

The `docker rm -f ... || true` command removes the previous container if it exists and allows the pipeline to continue if it does not exist.

**Screenshot 18 – Updated Docker Image stage**

![Screenshot 18](./screenshots/screenshot-18.png)

### Step 10: Running the Jenkins Pipeline

After updating the pipeline script, I selected **Build Now** to execute the pipeline again.

I monitored the Console Output and checked the status of each stage.

The pipeline included activities such as:

- Git Checkout
- Build and Test
- Docker Image
- Docker Deploy
- Docker Push

**Screenshot 19 – Starting the Jenkins pipeline**

![Screenshot 19](./screenshots/screenshot-19.png)

**Screenshot 20 – Successful Jenkins pipeline execution**

![Screenshot 20](./screenshots/screenshot-20.png)

### Step 11: Verifying the Docker Hub Repository

After the Docker Push stage completed, I opened Docker Hub and checked the repository list.

I verified that the application image was available in the expected repository.

The image can be identified using the repository name and tag.

Example:

```bash
docker pull YOUR_DOCKERHUB_USERNAME/workshop-app:v1
```

Replace the username with the actual Docker Hub account name.

**Screenshot 21 – Docker Hub repository**

![Screenshot 21](./screenshots/screenshot-21.png)

**Screenshot 22 – Uploaded Docker image**

![Screenshot 22](./screenshots/screenshot-22.png)

## 4. Day 22 Result

The Docker Push stage was configured in Jenkins, Docker Hub credentials were added, and the pipeline was used to publish the Docker image.

This practical demonstrated how Jenkins can automate the process of building and publishing Docker images.

---

# Part B – Day 23: Jenkins Node and Agent Configuration

## 5. Introduction to Jenkins Nodes

Jenkins supports distributed build execution through nodes and agents.

Instead of executing every task on the Jenkins controller, Jenkins can assign build tasks to separate machines called agents.

This helps distribute workloads and provides flexibility in CI/CD environments.

### Main Components

- **Controller:** Manages Jenkins configuration, jobs and build scheduling.
- **Agent:** Executes the build tasks assigned by the controller.
- **Node:** A machine configured to participate in Jenkins execution.
- **Executor:** A slot that allows a node to execute a build.

## 6. Objectives

- Understand Jenkins distributed architecture.
- Create a new EC2 instance for an agent.
- Add a permanent agent in Jenkins.
- Configure SSH-based agent connectivity.
- Install Docker on the agent machine.
- Configure Maven and JDK tools.
- Assign a pipeline to a particular Jenkins agent.
- Understand agent connection troubleshooting.

## 7. Practical Implementation

### Step 12: Creating a New EC2 Instance

I opened the AWS Management Console and navigated to the EC2 service.

I selected **Launch Instance** and created a new EC2 instance named:

`slave-1`

This instance was intended to act as a Jenkins agent machine.

**Screenshot 23 – Launching a new EC2 instance**

![Screenshot 23](./screenshots/screenshot-23.png)

### Step 13: Selecting the Operating System and Instance Type

I selected Ubuntu Server as the operating system.

The configuration used in the reference practical was:

| Setting | Selected Value |
|---|---|
| Instance name | `slave-1` |
| Operating system | Ubuntu Server |
| Instance type | `t3.small` |
| Key pair | `aws` |

The instance type determines the CPU and memory resources available to the agent.

**Screenshot 24 – Selecting Ubuntu and instance type**

![Screenshot 24](./screenshots/screenshot-24.png)

### Step 14: Configuring Network and Storage

I configured the networking and storage options.

The settings used were:

- Default VPC
- Public IP enabled
- Security Group: `launch-wizard-7`
- Storage: 20 GiB
- Volume type: gp3

For SSH connectivity, the security group must allow inbound SSH traffic from the Jenkins controller's network or approved source address.

After reviewing the settings, I launched the instance.

**Screenshot 25 – EC2 network configuration**

![Screenshot 25](./screenshots/screenshot-25.png)

**Screenshot 26 – EC2 storage configuration**

![Screenshot 26](./screenshots/screenshot-26.png)

### Step 15: Opening the Jenkins Nodes Section

I returned to the Jenkins dashboard.

I opened:

**Manage Jenkins → Nodes**

The Nodes page displays the machines configured to participate in Jenkins build execution.

**Screenshot 27 – Opening Jenkins Nodes**

![Screenshot 27](./screenshots/screenshot-27.png)

### Step 16: Adding a New Jenkins Node

Initially, the Built-In Node was displayed.

I selected **New Node** to create another node.

I entered the new node name and selected **Permanent Agent** as the node type.

A permanent agent remains configured in Jenkins and can be used whenever it is online and available.

**Screenshot 28 – Selecting New Node**

![Screenshot 28](./screenshots/screenshot-28.png)

### Step 17: Configuring the New Agent

I configured the agent with the following details:

| Setting | Value |
|---|---|
| Node name | `slave-1` |
| Node type | Permanent Agent |
| Number of executors | `1` |
| Remote root directory | `/home/ubuntu` |
| Label | `slave-1` |

The remote root directory is the location where Jenkins stores agent-related files and workspaces.

The label helps identify the agent when assigning pipeline jobs.

**Screenshot 29 – Jenkins agent configuration**

![Screenshot 29](./screenshots/screenshot-29.png)

### Step 18: Configuring SSH Connection

I selected **Launch agents via SSH** as the launch method.

I entered the private IP address of the EC2 agent instance and selected the appropriate SSH credential.

The Jenkins controller uses this connection to start the agent process.

For a secure setup, the SSH host key should be verified using a trusted host-key strategy rather than disabling host verification.

The Jenkins controller must also be able to reach the agent through the configured network and SSH port.

**Screenshot 30 – SSH launch configuration**

![Screenshot 30](./screenshots/screenshot-30.png)

**Screenshot 31 – Selecting SSH credentials**

![Screenshot 31](./screenshots/screenshot-31.png)

**Screenshot 32 – Agent connection settings**

![Screenshot 32](./screenshots/screenshot-32.png)

### Step 19: Checking the Agent Status

After saving the node configuration, I returned to the Jenkins Nodes page.

I checked the newly created `slave-1` agent.

Initially, the agent was not fully connected and its system details were displayed as unavailable.

**Screenshot 33 – Jenkins Nodes list**

![Screenshot 33](./screenshots/screenshot-33.png)

### Step 20: Identifying the Agent Connection Issue

I opened the agent details page and checked the connection status.

Jenkins displayed an error indicating that the agent process could not be launched.

This meant that the SSH connection or the agent environment required further configuration.

Possible areas to check include:

- SSH connectivity between controller and agent.
- Correct SSH username and credential.
- Remote root directory permissions.
- Java availability on the agent.
- Security group rules.
- Network connectivity.

**Screenshot 34 – Jenkins agent offline status**

![Screenshot 34](./screenshots/screenshot-34.png)

### Step 21: Taking the Agent Temporarily Offline

I opened the option to take the agent temporarily offline.

This option is useful when an agent requires maintenance or troubleshooting.

I used this option while checking the agent configuration.

**Screenshot 35 – Taking the agent offline**

![Screenshot 35](./screenshots/screenshot-35.png)

### Step 22: Updating Packages on the Agent Machine

I connected to the Ubuntu EC2 agent through the terminal.

Before installing the required software, I updated the package list.

Command:

```bash
sudo apt update
```

This command refreshes the available package information.

**Screenshot 36 – Updating Ubuntu packages**

![Screenshot 36](./screenshots/screenshot-36.png)

### Step 23: Installing Docker on the Agent

I installed Docker using the Ubuntu package manager.

Command:

```bash
sudo apt install docker.io -y
```

After installation, I checked the Docker version:

```bash
docker --version
```

I also checked the Docker service:

```bash
sudo systemctl status docker
```

If the service is not running, it can be started using:

```bash
sudo systemctl enable --now docker
```

**Screenshot 37 – Installing Docker**

![Screenshot 37](./screenshots/screenshot-37.png)

### Step 24: Configuring Docker Permissions

I added the Ubuntu user to the Docker group.

Command:

```bash
sudo usermod -aG docker ubuntu
```

I checked the group membership:

```bash
groups ubuntu
```

The user must start a new login session for the updated group membership to take effect.

**Security note:** Membership in the Docker group grants powerful control over the Docker daemon and can provide root-level access to the machine. Only trusted users should receive this permission.

**Screenshot 38 – Docker group configuration**

![Screenshot 38](./screenshots/screenshot-38.png)

### Step 25: Assigning the Pipeline to the Agent

I returned to the Jenkins pipeline configuration and updated the agent block.

Example:

```groovy
pipeline {
    agent {
        label 'slave-1'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/radhikagiddalur-cell/workshop_app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
    }
}
```

The label `slave-1` tells Jenkins to execute the pipeline on an available agent with that label.

The agent must have the required tools and permissions before the pipeline can execute successfully.

**Screenshot 39 – Updating the Jenkins agent block**

![Screenshot 39](./screenshots/screenshot-39.png)

### Step 26: Configuring Maven in Jenkins Tools

I opened:

**Manage Jenkins → Tools**

I added a Maven installation with the following configuration:

| Setting | Value |
|---|---|
| Name | `m1` |
| Installation | Automatic installation |
| Version | `3.10.3` |

Maven is used to compile Java applications, manage dependencies and create application packages.

**Screenshot 40 – Maven configuration**

![Screenshot 40](./screenshots/screenshot-40.png)

### Step 27: Configuring JDK

In the same Tools section, I added a JDK installation.

The configuration was:

| Setting | Value |
|---|---|
| Name | `jdk25` |
| Installation | Automatic installation |

The JDK provides the Java compiler and runtime components required for building Java applications.

**Screenshot 41 – JDK configuration**

![Screenshot 41](./screenshots/screenshot-41.png)

### Step 28: Installing the Eclipse Temurin Plugin

I opened the Available Plugins section and searched for the Eclipse Temurin installer.

I selected the plugin and completed the installation process.

This plugin provides additional JDK installation options through Adoptium.

**Screenshot 42 – Searching for Eclipse Temurin**

![Screenshot 42](./screenshots/screenshot-42.png)

**Screenshot 43 – Installing the plugin**

![Screenshot 43](./screenshots/screenshot-43.png)

### Step 29: Selecting the JDK Version

After installing the required plugin, I returned to the JDK configuration.

I selected the Adoptium installation option and configured the required JDK version.

The version used in the reference practical was:

`jdk-25.0.5.1+2`

**Screenshot 44 – Selecting JDK version**

![Screenshot 44](./screenshots/screenshot-44.png)

### Step 30: Adding Maven and JDK to the Pipeline

I returned to the pipeline script and added the tools block.

Example:

```groovy
pipeline {
    agent {
        label 'slave-1'
    }

    tools {
        maven 'm1'
        jdk 'jdk25'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/radhikagiddalur-cell/workshop_app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
    }
}
```

The names in the tools block must match the installation names configured in Jenkins.

**Screenshot 45 – Adding the tools block**

![Screenshot 45](./screenshots/screenshot-45.png)

### Step 31: Checking Jenkins Agent Status

After completing the configuration, I returned to the Jenkins Nodes page.

I checked the connection status of the `slave-1` agent.

At the end of the practical session, the agent was still showing as offline and required additional troubleshooting.

**Screenshot 46 – Final Jenkins agent status**

![Screenshot 46](./screenshots/screenshot-46.png)

**Screenshot 47 – Jenkins agent configuration details**

![Screenshot 47](./screenshots/screenshot-47.png)

**Screenshot 48 – Final pipeline configuration**

![Screenshot 48](./screenshots/screenshot-48.png)

---

## 8. Important Troubleshooting Notes

### Problem 1: Docker container name already in use

**Reason:** A container with the same name already exists.

**Solution:**

```bash
docker ps -a
docker rm -f workshop-app
```

Then execute the deployment stage again.

### Problem 2: Jenkins agent is offline

**Possible reasons:**

- SSH connection failure.
- Incorrect SSH credentials.
- Java is missing on the agent.
- Incorrect remote root directory.
- Security group or network restrictions.

**Useful checks on the Ubuntu agent:**

```bash
java -version
whoami
hostname
df -h
```

Check SSH connectivity from the Jenkins controller using the configured agent address and approved credentials.

### Problem 3: Docker permission denied

Check Docker service:

```bash
sudo systemctl status docker
```

Check user groups:

```bash
groups
```

After changing group membership, start a new login session and test Docker access again.

### Problem 4: Maven or JDK tool not found

Verify the configured tool names under:

**Manage Jenkins → Tools**

The names in the Jenkinsfile must exactly match the configured Maven and JDK installation names.

---

## 9. Learning Outcomes

After completing Day 22 and Day 23, I learned:

1. How to configure Docker Hub credentials in Jenkins.
2. How to add a Docker Push stage to a pipeline.
3. How to build and tag Docker images.
4. How to push Docker images to Docker Hub.
5. How to identify and resolve Docker container name conflicts.
6. How Jenkins uses nodes and agents.
7. How to create an EC2 instance for a Jenkins agent.
8. How to configure SSH-based agent connectivity.
9. How to install Docker on an Ubuntu machine.
10. How to configure Maven and JDK in Jenkins.
11. How to assign a pipeline to a specific Jenkins agent.
12. How to identify common Jenkins agent connection issues.

## 10. Conclusion

In Day 22, I learned how to integrate Docker Hub with Jenkins by configuring credentials, building Docker images, adding a Docker Push stage and verifying the published image.

In Day 23, I learned about Jenkins distributed architecture and configured a separate EC2 instance as a Jenkins agent. I also installed Docker and configured Maven and JDK tools.

Although the agent was still offline at the end of the practical session, the implementation helped me understand Jenkins node configuration, agent connectivity, tool management and Docker integration in CI/CD pipelines.

