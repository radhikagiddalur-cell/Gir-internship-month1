# Day 22 & 23 – Jenkins Node & Docker Push

**Name:** Giddalur Radhika  
**ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Jenkins Node & Docker Push

---

## Introduction

Jenkins is an open-source automation server used to build, test, and deploy applications. It automates software delivery through jobs and pipelines. Jenkins also supports distributed builds, allowing work to run on separate machines called agents.

Docker packages an application and its dependencies into a container image. Jenkins can build an image and publish it to Docker Hub as part of a CI/CD pipeline.

In this practical, I configured a Docker Push stage in a Jenkins pipeline and created a separate Amazon EC2 instance to configure as a Jenkins agent.

## Objectives

- Understand Jenkins controllers, nodes, agents, and executors.
- Configure Docker Hub credentials securely in Jenkins.
- Build, tag, and push a Docker image from a Jenkins pipeline.
- Create an EC2 instance for use as a Jenkins agent.
- Configure the agent connection through SSH.
- Prepare the agent with Docker and configure Maven and JDK tools in Jenkins.

## Concepts

### Jenkins nodes

Jenkins uses a distributed architecture to execute build tasks across multiple machines.

- **Controller:** The main Jenkins service. It manages configuration, jobs, and build scheduling.
- **Agent:** A machine that connects to the controller and runs assigned build tasks.
- **Node:** A machine configured to participate in Jenkins build execution. The controller and agents are nodes.
- **Executor:** A slot on a node that allows it to run a build task.

Agents help distribute workloads and keep build execution flexible.

### Docker Push using Jenkins

Docker Push uploads a locally available Docker image to a registry such as Docker Hub. A typical pipeline process is:

1. Store Docker Hub credentials in Jenkins.
2. Build the application image.
3. Tag the image with the registry username and repository name.
4. Authenticate to Docker Hub using the stored Jenkins credential.
5. Push the image to Docker Hub.
6. Verify the repository and image tag.

---

## Practical Implementation

> **Screenshot instructions:** Add your own practical screenshots in the `screenshots/` folder, then replace each screenshot placeholder below with a Markdown image link. Example: `![Elastic IP allocation](screenshots/01-elastic-ip.png)`. You can also paste GitHub image URLs directly. Do not upload passwords, access keys, private keys, or other secrets.

### Part A – Configure Docker Push in Jenkins

#### Step 1: Allocate an Elastic IP address

1. Open the AWS Management Console and navigate to **EC2 → Elastic IP addresses**.
2. Stop the existing EC2 instance if required by the practical.
3. Choose **Allocate Elastic IP address** and complete the allocation.
4. Associate the address with the intended EC2 instance when required.

An Elastic IP is a static public IPv4 address that can be associated with an EC2 instance. It provides a consistent public address rather than relying on an automatically assigned public IP.

**Screenshot:** Add the Elastic IP allocation and association screenshots here.

#### Step 2: Check and remove the existing Docker image

Connect to the EC2 instance and list the available Docker images:

```bash
sudo docker images
```

If the old image `workshop-app:v1` is present and it is safe to remove, run:

```bash
sudo docker rmi -f workshop-app:v1
```

Run `sudo docker images` again to verify the removal. Make sure no running container depends on the image before removing it.

**Screenshot:** Add the terminal screenshot showing the image list and removal.

#### Step 3: Add a Docker Push stage to the Jenkins pipeline

Open the Jenkins pipeline configuration and add a Docker Push stage after the image build stage. The stage should:

- Use the Jenkins credential ID `docker-cred`.
- Tag the image with the correct Docker Hub username and repository.
- Push the tagged image to Docker Hub.

Use your own Docker Hub username and repository name in the pipeline. Do not write a Docker Hub password or access token directly in the Jenkinsfile.

**Illustrative Declarative Pipeline stage** (adjust the image name and tag to match your pipeline):

```groovy
stage('Docker Push') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'docker-cred',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )]) {
            sh '''
                echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                docker tag workshop-app:v1 "$DOCKER_USER/workshop-app:v1"
                docker push "$DOCKER_USER/workshop-app:v1"
                docker logout
            '''
        }
    }
}
```

**Screenshot:** Add the Jenkins pipeline script screenshot here.

#### Step 4: Open Jenkins Credentials

1. Sign in to Jenkins.
2. Open **Manage Jenkins**.
3. Select **Credentials** under the Security section.
4. Open the appropriate credentials store/domain.

Jenkins Credentials securely stores authentication details used by jobs and pipelines.

**Screenshot:** Add the Jenkins Credentials page screenshot here.

#### Step 5: Select the credential type

1. Select **Add Credentials**.
2. Choose **Username with password** as the credential type.

This type stores a username and password (or registry access token) as one credential.

**Screenshot:** Add the credential type selection screenshot here.

#### Step 6: Enter Docker Hub credentials

Enter the Docker Hub username and a Docker Hub access token (recommended) in the password field.

Use these values:

- **ID:** `docker-cred`
- **Description:** `docker-credentials`

Save the credential. The ID is referenced by the Jenkins pipeline. Never include the actual password or token in this README or a screenshot.

**Screenshot:** Add the credential form screenshot after hiding sensitive values.

#### Step 7: Verify the credential

Return to the Credentials page and confirm that `docker-cred` appears in the credential list. The secret value should remain hidden.

**Screenshot:** Add the credentials list screenshot here.

#### Step 8: Identify the Docker Deploy stage error

Trigger the Jenkins pipeline and inspect **Console Output** if the Docker Deploy stage fails.

In this practical, the error indicated that a container named `workshop-app` was already in use. Docker cannot create another container with the same name while the existing container still owns that name.

**Screenshot:** Add the failed build and relevant Console Output screenshots here.

#### Step 9: Update the Docker pipeline stages

Update the Docker Image and Docker Deploy stages to handle the existing image/container correctly.

For example, before starting a container with a fixed name, check whether an old container exists and remove it if appropriate. Confirm that the image is rebuilt as `workshop-app:v1` and that the deployment uses the intended port, `8081`.

An example cleanup command is:

```bash
docker rm -f workshop-app || true
```

Only use this if replacing the existing container is intended. Then build and run the updated image using the commands or pipeline steps appropriate to your application.

**Screenshot:** Add the updated pipeline script screenshot here.

#### Step 10: Run the Jenkins pipeline

1. Save the updated pipeline configuration.
2. Select **Build Now**.
3. Open the build details and inspect the stage view and Console Output.
4. Confirm that the required stages, including Docker Push, complete successfully.

**Screenshot:** Add the successful Jenkins pipeline screenshot here.

#### Step 11: Verify the Docker Hub repository

Open Docker Hub and check the repository and image tag. In this practical, the repository was `saiviharika/workshop-app`.

Verify that the expected image tag is present. Replace the example repository name with your own if it differs.

**Screenshot:** Add the Docker Hub repository screenshot here.

---

### Part B – Create and configure a Jenkins agent

#### Step 12: Create a new EC2 instance

1. Open **AWS Management Console → EC2 → Instances**.
2. Select **Launch instance**.
3. Set the instance name to `slave-1`.
4. Select the Ubuntu Server image used in your lab.

The instance is intended to act as a Jenkins agent. Confirm the currently supported Ubuntu image and version in your AWS account before launching.

**Screenshot:** Add the EC2 instance launch configuration screenshot here.

#### Step 13: Select the instance type and key pair

Configure the instance with:

- **Instance type:** `t3.small`
- **Key pair:** `aws`

The instance type determines the available compute resources. The key pair is used for secure SSH access. Keep the private key file private and do not add it to Git.

**Screenshot:** Add the instance type and key pair screenshot here.

#### Step 14: Configure networking and storage

The practical used these settings:

- **VPC:** Default VPC
- **Public IP:** Enabled
- **Security group:** `launch-wizard-7`
- **Storage:** 20 GiB
- **Volume type:** `gp3`

Review the security group rules. Allow SSH only from trusted sources, and ensure the Jenkins controller can reach the agent on the required network path. Avoid exposing SSH broadly to the internet.

**Screenshot:** Add the network and storage configuration screenshots here.

#### Step 15: Open the Jenkins Nodes section

In Jenkins, open **Manage Jenkins → Nodes**. This section is used to manage the controller and connected agents.

**Screenshot:** Add the Jenkins Nodes page screenshot here.

#### Step 16: Add a new node

1. Select **New Node**.
2. Enter the node name `slave-1`.
3. Select **Permanent Agent**.
4. Continue to the node configuration page.

A permanent agent remains configured in Jenkins and can be used whenever it is online and available.

**Screenshot:** Add the New Node page screenshot here.

#### Step 17: Configure the new node

Enter the node configuration. The practical used the following values:

- **Node name:** `slave-1` (use the same exact name consistently)
- **Type:** Permanent Agent

**Screenshot:** Add the node type configuration screenshot here.

#### Step 18: Configure agent details

Set the following values:

- **Number of executors:** `1`
- **Remote root directory:** `/home/ubuntu`
- **Label:** `slave-1`

The remote root directory is the working directory on the agent. The label can be used by a pipeline to select this agent.

**Screenshot:** Add the agent details screenshot here.

#### Step 19: Configure the SSH connection

1. Select **Launch agents via SSH**.
2. Enter the agent's reachable IP address or hostname.
3. Select the Jenkins SSH credential for the Ubuntu user.
4. Configure the host key verification strategy.
5. Save the node configuration.

The original practical used the private IP `172.31.36.254` and the non-verifying host key strategy. Your agent's IP may be different. Prefer a secure host-key verification strategy in production; the non-verifying strategy weakens protection against host impersonation.

**Screenshot:** Add the SSH launch configuration and credential selection screenshots here.

#### Step 20: Check the added node

Return to the Nodes list and inspect `slave-1`. If system details show `N/A` or the node is offline, the SSH connection has not yet been established successfully.

**Screenshot:** Add the Nodes list screenshot here.

#### Step 21: Identify the agent connection issue

Open the agent page and inspect its status and launch log. In this practical, the node was offline and Jenkins reported that it could not launch the agent process.

Use the displayed log message to identify the cause. Common checks include SSH reachability, username and key credentials, permissions on the remote root directory, and the Java runtime on the agent.

**Screenshot:** Add the offline status and agent log screenshots here.

#### Step 22: Take the agent temporarily offline

Use the **Temporarily Offline** option when the agent needs maintenance or troubleshooting. Enter a short reason if the page provides a reason field.

After fixing the issue, bring the node back online and verify its status.

**Screenshot:** Add the temporarily offline confirmation screenshots here.

#### Step 23: Update packages on the agent

Connect to the `slave-1` EC2 instance using SSH and update the package index:

```bash
sudo apt update
```

This refreshes the package information before installing the required software.

**Screenshot:** Add the terminal screenshot here.

#### Step 24: Install Docker on the agent

Install Docker using:

```bash
sudo apt install docker.io -y
```

Docker is needed on the agent because the pipeline performs Docker-related operations. Verify the installation:

```bash
docker --version
```

**Screenshot:** Add the Docker installation screenshot here.

#### Step 25: Add the Ubuntu user to the Docker group

Run:

```bash
sudo usermod -aG docker ubuntu
groups ubuntu
```

This adds `ubuntu` to the Docker group. Group membership normally takes effect in a new login session, so reconnect or start a new session before testing Docker without `sudo`.

**Screenshot:** Add the Docker group membership screenshot here.

#### Step 26: Select the agent in the pipeline

Return to the Jenkins pipeline configuration and set the agent label to `slave-1`, so the pipeline is scheduled on the configured agent.

For a Declarative Pipeline, the agent section can look like:

```groovy
pipeline {
    agent { label 'slave-1' }

    stages {
        // Add the pipeline stages here.
    }
}
```

Keep the rest of your existing pipeline stages inside the `stages` block.

**Screenshot:** Add the updated pipeline agent block screenshot here.

#### Step 27: Configure Maven in Jenkins Tools

1. Open **Manage Jenkins → Tools**.
2. Add a Maven installation.
3. Set the name to `m1`.
4. Enable automatic installation.
5. Select the Apache Maven source and version `3.10.3` if it is available in your Jenkins installer list.

Maven is a build automation tool commonly used to compile Java applications and manage dependencies.

**Screenshot:** Add the Maven tool configuration screenshots here.

#### Step 28: Add a JDK configuration

In the same Tools section, add a JDK installation with the name `jdk25` and enable automatic installation.

A JDK is required to compile and run Java applications. Ensure that the selected JDK version is compatible with the project and the Jenkins agent environment.

**Screenshot:** Add the JDK configuration screenshot here.

#### Step 29: Install the Eclipse Temurin plugin

1. Open **Manage Jenkins → Plugins → Available plugins**.
2. Search for **Eclipse Temurin installer**.
3. Select the plugin and install it using the available installation option.
4. Restart Jenkins if the plugin installation process requires it.

The plugin provides an installer option for configuring JDK distributions from Adoptium/Eclipse Temurin.

**Screenshot:** Add the plugin search and installation screenshots here.

#### Step 30: Select the JDK version

Return to **Manage Jenkins → Tools** and edit the `jdk25` configuration.

1. Select **Install from adoptium.net**.
2. Choose `jdk-25.0.5.1+2` if that exact version is available in the installer list.
3. Save the tool configuration.

This completes the JDK installation configuration described in the supplied practical notes.

**Screenshot:** Add the JDK version selection screenshot here.

---

## Important verification checklist

- [ ] Jenkins credential `docker-cred` is configured without exposing its secret.
- [ ] The pipeline builds the expected Docker image.
- [ ] The Docker image is tagged with the correct Docker Hub repository.
- [ ] The Docker Push stage completes successfully.
- [ ] The image and tag are visible in Docker Hub.
- [ ] The `slave-1` EC2 instance is running and reachable by SSH.
- [ ] The Jenkins agent is online and has the expected label.
- [ ] Docker is installed on the agent and the Ubuntu user has the required group membership.
- [ ] Maven `m1` and JDK `jdk25` are configured in Jenkins Tools.
- [ ] The pipeline is configured to use the intended agent.

## Result

The Jenkins pipeline was configured to build and push the Docker image to Docker Hub. A separate EC2 instance was created and configured as a Jenkins agent, and the required Docker, Maven, and JDK tool settings were prepared in Jenkins.

**Note:** The supplied practical notes report that the agent initially showed an offline/launch error. Only describe the agent as successfully connected if your final Jenkins Nodes page confirms that it is online. Add your final verification screenshot if available.

## Learning Outcomes

- Learned how Jenkins credentials can be used for Docker Hub authentication.
- Understood how Docker images are tagged and pushed through a Jenkins pipeline.
- Learned how to create and configure an EC2 instance as a Jenkins agent.
- Practised configuring SSH-based agent access.
- Understood how Jenkins labels and executors help distribute pipeline workloads.
- Learned how to configure Maven and JDK installations in Jenkins Tools.

---

## Suggested Git repository structure

```text
your-repository/
├── README.md
└── screenshots/
    ├── 01-elastic-ip.png
    ├── 02-docker-images.png
    ├── 03-docker-push-stage.png
    └── ...
```

Add your practical images to `screenshots/` and update the matching image links in this README. Use numbered filenames in the order the screenshots appear. Before pushing, check that no passwords, tokens, private keys, or sensitive AWS details are visible.
