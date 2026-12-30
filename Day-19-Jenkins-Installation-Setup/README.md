
# Day 19 – Jenkins Installation, Configuration and Setup

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Jenkins Installation, Configuration and Setup

---

## 1. Introduction

Jenkins is an open-source automation server widely used in DevSecOps and software development. It helps automate repetitive activities such as building applications, running tests, performing code analysis and deploying software.

Jenkins supports Continuous Integration (CI) and Continuous Delivery/Deployment (CD). It allows developers to automate software workflows instead of performing every activity manually.

Jenkins provides a web-based dashboard through which users can:

- Create and manage automation jobs.
- Configure build environments.
- Connect source code repositories.
- Install and manage plugins.
- Monitor build execution.
- View console output and build history.
- Configure automated pipelines.

In this practical session, Jenkins was installed on an AWS EC2 Ubuntu instance. The initial configuration was completed, a pipeline job was created and executed, and the Pipeline Stage View plugin was installed to visualize the pipeline stages.

## 2. Objectives

The main objectives of this practical session were:

1. Understand Jenkins and its role in DevSecOps.
2. Launch an Ubuntu EC2 instance on AWS.
3. Connect to the EC2 instance using SSH.
4. Install and verify Java.
5. Configure the Jenkins package repository.
6. Install and start the Jenkins service.
7. Access Jenkins through a web browser.
8. Complete the initial administrator configuration.
9. Explore the Jenkins dashboard.
10. Create and execute a basic pipeline job.
11. Verify the build through console output.
12. Install and explore the Pipeline Stage View plugin.

## 3. What is Jenkins?

Jenkins is an automation server that helps software teams automate different stages of the software development lifecycle.

For example, when developers update application code, Jenkins can be configured to retrieve the source code, build the application, execute tests and prepare it for deployment.

### 3.1 Important Features of Jenkins

- **Open Source:** Jenkins is freely available and supported by a large community.
- **Automation:** Automates repetitive software development tasks.
- **Plugin Support:** Provides integrations with many development tools.
- **Pipeline Support:** Organizes multiple activities into a single workflow.
- **Build Monitoring:** Displays build history and execution results.
- **Integration:** Connects with tools such as Git, Maven, Docker and SonarQube.
- **Extensibility:** Can be customized according to project requirements.

## 4. Installation Requirements

Before installing Jenkins, the following requirements should be available.

| Requirement | Purpose |
|---|---|
| Ubuntu Server | Operating system used for the Jenkins server |
| AWS EC2 | Provides the cloud-based virtual machine |
| Java 21 or later supported version | Runtime environment for Jenkins |
| Internet connectivity | Downloads Jenkins packages and plugins |
| SSH access | Connects to the EC2 instance |
| Web browser | Opens the Jenkins dashboard |
| Port 8080 | Default Jenkins web access port |
| Sufficient storage and memory | Supports Jenkins and its build activities |

**Note:** Jenkins requires a compatible Java version. Check the official Java support policy before selecting a runtime for a particular Jenkins release.

## 5. Java Runtime Environment

Jenkins is a Java-based application and requires Java to run.

Java provides the runtime environment in which the Jenkins server executes. The Java version used to run Jenkins must be supported by the installed Jenkins release.

### Importance of Java

- Provides the runtime environment for Jenkins.
- Allows Jenkins services to start and operate.
- Supports Jenkins core components and plugins.
- Helps maintain compatibility with the Jenkins release.

The Java runtime used by the Jenkins server is different from the JDK that a project may require to compile its application.

## 6. Jenkins Installation Methods

Jenkins can be installed in different environments.

### 6.1 Local Installation

Jenkins can be installed directly on a personal computer. This is useful for learning Jenkins and practising basic automation.

### 6.2 Server-Based Installation

Jenkins can be installed on a dedicated Linux or Windows server. This provides a centralized environment for managing automation jobs.

### 6.3 Cloud-Based Installation

Jenkins can be hosted on cloud platforms such as AWS EC2. This allows users to access the Jenkins server remotely through a browser.

In this practical session, AWS EC2 was used to host Jenkins.

## 7. Jenkins Architecture

Jenkins commonly uses a controller-agent architecture.

### Jenkins Controller

The controller is responsible for:

- Managing Jenkins configuration.
- Scheduling jobs.
- Managing users and permissions.
- Maintaining build information.
- Coordinating agents.

### Jenkins Agent

An agent is a machine or execution environment that performs assigned build tasks.

Agents can execute activities such as:

- Checking out source code.
- Compiling applications.
- Running automated tests.
- Building container images.

For this introductory practical, Jenkins was installed on a single EC2 instance and the basic pipeline was executed in the configured Jenkins environment.

## 8. Jenkins Dashboard

The Jenkins dashboard is the main web interface used to manage Jenkins.

Important dashboard components include:

| Component | Description |
|---|---|
| New Item | Creates a new Jenkins job |
| Build Queue | Displays jobs waiting for execution |
| Build Executor Status | Displays executor activity |
| Manage Jenkins | Opens administration and configuration settings |
| Jobs | Displays the available Jenkins jobs |
| Build History | Shows previous job executions |

The dashboard provides a centralized view of Jenkins activities.

## 9. Jenkins Jobs

A Jenkins job is a configured automation task that Jenkins can execute.

Common job types include:

| Job Type | Description |
|---|---|
| Freestyle Project | Used to configure individual build and automation tasks |
| Pipeline | Defines a sequence of automation stages |
| Multibranch Pipeline | Discovers and manages pipelines from multiple repository branches |

A job can be started manually or automatically through configured triggers.

Jenkins records the execution result and provides console output for troubleshooting.

## 10. Jenkins Plugins

Plugins extend Jenkins functionality and help integrate it with external tools.

Common plugins include:

| Plugin | Purpose |
|---|---|
| Git Plugin | Connects Jenkins with Git repositories |
| GitHub Plugin | Supports GitHub-related integration |
| Pipeline Plugin | Provides pipeline creation and execution features |
| Maven Integration Plugin | Supports Maven build activities |
| Docker Pipeline Plugin | Supports Docker operations in pipelines |
| SonarQube Scanner Plugin | Supports SonarQube code-quality integration |
| Pipeline Stage View | Displays pipeline stages and their results |

Plugins can be installed and managed through the Jenkins administration interface.

Only install plugins that are required for the project, and keep them updated.

## 11. Jenkins Configuration

Jenkins configuration controls how the automation server operates.

### 11.1 Global Tool Configuration

Global tool configuration allows Jenkins administrators to define tools required for automation.

Examples include:

- Java
- Maven
- Git

### 11.2 Job Configuration

Job configuration defines the settings for an individual Jenkins job.

It may include:

- Job name and description.
- Source code repository.
- Branch name.
- Build triggers.
- Pipeline definition.
- Build environment.

### 11.3 Build Triggers

Build triggers determine when a Jenkins job should start.

Examples include:

- Manual build using **Build Now**.
- Scheduled execution.
- Source code repository events.
- Webhook-based triggers.

## 12. Jenkins Pipeline

A Jenkins pipeline is a sequence of automated stages used to perform software development activities.

A pipeline can include:

1. Source code checkout.
2. Application build.
3. Automated testing.
4. Code-quality analysis.
5. Application deployment.

Pipeline instructions are commonly maintained in a file called `Jenkinsfile`. Jenkins supports Declarative and Scripted pipeline syntax.

### Basic Pipeline Structure

```groovy
pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                echo 'Git Checkout stage'
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage'
            }
        }

        stage('Test') {
            steps {
                echo 'Test stage'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage'
            }
        }
    }
}
```

**Note:** This is a demonstration pipeline. The `echo` commands display messages; they do not actually clone a repository, build an application, run tests or deploy software.

---

# 13. Practical Implementation – Jenkins Installation on AWS EC2

In this practical session, Jenkins was installed and configured on an AWS EC2 Ubuntu instance.

The practical work covered:

- Launching an EC2 instance.
- Configuring network access.
- Connecting to Ubuntu through SSH.
- Installing Java.
- Adding the Jenkins repository.
- Installing and starting Jenkins.
- Unlocking and configuring Jenkins.
- Creating a pipeline job.
- Executing the pipeline.
- Installing Pipeline Stage View.
- Verifying the pipeline stages.

## Step 1: Launch an AWS EC2 Instance

1. Open the AWS Management Console.
2. Sign in to the AWS account used for the practical.
3. Search for **EC2** in the AWS services search bar.
4. Open the EC2 dashboard.
5. Select **Instances** from the navigation menu.
6. Click **Launch instances**.
7. Enter the instance name:

```text
Jenkins-master
```

8. Under Application and OS Images, select Ubuntu Server.
9. Select the required Ubuntu version.

**Screenshot 1 – AWS EC2 Launch Page**

This screenshot shows the EC2 launch interface where a new virtual machine is created.

<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 30 17 PM" src="https://github.com/user-attachments/assets/3a705b41-ca60-4f43-9cb3-a648319bcd69" />


**Screenshot 2 – Instance Name and Operating System**

This screenshot shows the instance name `Jenkins-master` and the selected Ubuntu operating system.

![Screenshot 2 – Instance name and Ubuntu selection](https://github.com/user-attachments/assets/4bc0ed81-6f94-4b8c-9651-0befa9453f16)

## Step 2: Select Instance Type and Key Pair

1. Under Instance type, select the instance type used in the practical:

```text
m7i-flex.large
```
<img width="1238" height="633" alt="757621521-aecdf7e2-f338-4651-825e-a4304abb4ccc-2" src="https://github.com/user-attachments/assets/0f131a4d-09de-41db-b7ae-4f07aac9b8d7" />

2. Under Key pair, select an existing key pair or create a new one.
3. Download the private key if a new key pair is created.
4. Store the private key securely.
5. Do not upload the private key to GitHub or share it publicly.

**Screenshot 3 – Instance Type and Key Pair**

This screenshot demonstrates the selected EC2 instance type and SSH key-pair configuration.


## Step 3: Configure Storage and Network Settings

1. Configure the root storage as 80 GB, as used in the practical.
2. Review the network settings.
3. Configure SSH access on TCP port 22.
4. Restrict SSH source access to your own IP address.
5. Add an inbound custom TCP rule for port 8080.
6. Restrict Jenkins access on port 8080 to your own IP address or another approved network.
7. Review the configuration before launching.
   
<img width="1847" height="941" alt="757622403-b373fba7-8c95-4786-9cc0-1cf43449a5fe" src="https://github.com/user-attachments/assets/0377b799-47b8-408b-9d77-23d3d88963cc" />

**Important network configuration:**

| Type | Port | Purpose |
|---|---:|---|
| SSH | 22 | Connect to the Ubuntu server |
| Custom TCP | 8080 | Access the Jenkins dashboard |
| HTTP | 80 | Only needed if a separate web service or proxy uses HTTP on this port |

Jenkins normally listens on port 8080. Opening port 80 alone will not make the Jenkins dashboard accessible.

**Screenshot 4 – EC2 Configuration Review**

This screenshot shows the EC2 configuration and network settings before the instance is launched.


## Step 4: Launch and Verify the EC2 Instance

1. Review the selected AMI, instance type, storage and security group.
2. Click **Launch instance**.
3. Return to the EC2 Instances page.
4. Wait until the instance state changes to `Running`.
5. Check that the instance status checks have passed.
6. Select the instance.
7. Copy its public IPv4 address or public IPv4 DNS.

**Expected result:** The Jenkins EC2 instance should be running and ready for SSH connectivity.

## Step 5: Connect to the EC2 Instance Using SSH

SSH provides secure remote access to the Ubuntu EC2 instance.

1. Open Terminal on macOS or an SSH-compatible terminal.
2. Navigate to the folder containing the downloaded private key.

Example:

```bash
cd ~/Downloads
```

3. Set restrictive permissions on the private key:

```bash
chmod 400 aws.pem
```

4. Connect to the instance:

```bash
ssh -i "aws.pem" ubuntu@<public-ipv4-address>
```

Replace:

- `aws.pem` with the actual private-key filename.
- `<public-ipv4-address>` with the public IP address of the EC2 instance.

5. If prompted to trust the server's host key, verify the destination and confirm the connection.

**Screenshot 5 – SSH Connection Command**

This screenshot demonstrates the SSH command used to connect to the Ubuntu EC2 instance.

<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/28f8df70-6c3e-471c-ab08-c8b50a2dd7fa" />



**Screenshot 6 – SSH Connection Process**

This screenshot shows the terminal connection process and the server login.

<img width="1325" height="691" alt="Screenshot 2026-12-23 at 9 31 30 PM" src="https://github.com/user-attachments/assets/ca8c4b1c-da30-4e29-9f1b-256561f14ad8" />


**Screenshot 7 – Successful Ubuntu Login**

This screenshot demonstrates the connected Ubuntu terminal. The prompt indicates that commands can now be executed on the EC2 instance.

<img width="1344" height="700" alt="Screenshot 2026-12-23 at 9 32 11 PM" src="https://github.com/user-attachments/assets/9b01591e-1e2f-4f12-9a92-9e5ac0b77710" />


## Step 6: Set and Verify the Server Hostname

A hostname provides a recognizable name for a server.

Set the hostname to `JenkinsMaster`:

```bash
sudo hostnamectl set-hostname JenkinsMaster
```

Verify the hostname:

```bash
hostname
```

Expected output:

```text
JenkinsMaster
```

This makes it easier to identify the Jenkins server when managing multiple cloud instances.

**Screenshot 8 – Hostname Configuration**

This screenshot shows the hostname command and its verification on the Ubuntu server.


## Step 7: Update the Ubuntu Package Repository

Before installing software, refresh the package index.

```bash
sudo apt update
```

To upgrade installed packages when appropriate:

```bash
sudo apt upgrade -y
```

Explanation:

- `sudo` runs the command with administrator privileges.
- `apt` is Ubuntu's package-management tool.
- `update` refreshes the available package information.
- `upgrade` installs available package updates.

**Screenshot 9 – Package Repository Update**

This screenshot demonstrates the package index update process.

<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 32 27 PM" src="https://github.com/user-attachments/assets/f042eead-1612-44c0-ad47-552297590da9" />

## Step 8: Check and Install Java

Jenkins requires a compatible Java runtime.

First, check whether Java is already installed:

```bash
java -version
```

If Java is missing, install a supported runtime.

For a standard Ubuntu installation, Java 21 can be installed using:

```bash
sudo apt install fontconfig openjdk-21-jre -y
```

Alternatively, Java 25 can also be used with a Jenkins release that supports it, provided the Ubuntu package repository offers that package.

Check package availability:

```bash
apt-cache policy openjdk-25-jre-headless
```

If the package is available and you intend to use Java 25, install it:

```bash
sudo apt install openjdk-25-jre-headless -y
```

Verify the installation:

```bash
java -version
```

**Expected result:** The terminal should display the installed Java version.

**Screenshot 10 – Java Installation and Verification**

This screenshot demonstrates the Java installation and version-checking process.

<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 32 45 PM" src="https://github.com/user-attachments/assets/9659c5fb-742a-4861-b7e1-a38d11f2ba8f" />

## Step 9: Prepare the Jenkins Repository Key Directory

Jenkins provides an official package repository for Debian-based distributions, including Ubuntu.

First, create the directory used to store repository signing keys:

```bash
sudo mkdir -p /etc/apt/keyrings
```

Download the Jenkins LTS repository signing key:

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

The signing key allows Ubuntu to verify packages downloaded from the Jenkins repository.

**Screenshot 11 – Jenkins Repository Signing Key**

This screenshot shows the command used to download the Jenkins repository key.

<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 33 14 PM" src="https://github.com/user-attachments/assets/4955c2c9-5366-4f38-89a1-3f945046bc83" />

## Step 10: Add the Jenkins LTS Repository

After downloading the repository key, add the Jenkins LTS repository.

Execute:

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | \
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

Refresh the package index:

```bash
sudo apt update
```

This allows Ubuntu to retrieve the available Jenkins packages from the official LTS repository.

**Screenshot 12 – Jenkins Repository Configuration**

This screenshot demonstrates the Jenkins repository configuration and package-index update.



## Step 11: Install Jenkins

Once Java and the Jenkins repository are configured, install Jenkins:

```bash
sudo apt install jenkins -y
```

The installation process downloads and configures Jenkins on the Ubuntu server.

After installation, enable Jenkins to start automatically when the instance boots:

```bash
sudo systemctl enable jenkins
```

Start the Jenkins service:

```bash
sudo systemctl start jenkins
```

Check its status:

```bash
sudo systemctl status jenkins
```

Expected service status:

```text
Active: active (running)
```

If the service is running, press `q` to exit the status screen.

**Screenshot 13 – Jenkins Package Installation**

This screenshot shows the Jenkins package installation process.

<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 33 43 PM" src="https://github.com/user-attachments/assets/5ff8d938-e19f-4ad0-889c-d2b6c2c49985" />

**Screenshot 14 – Jenkins Service Status**

This screenshot demonstrates the Jenkins service status after installation.

<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 33 50 PM" src="https://github.com/user-attachments/assets/27bea166-c21d-4fe5-8ae1-3ca6ec8be294" />

## Step 12: Verify Jenkins Service and Port


Check whether Jenkins is enabled:

```bash
sudo systemctl is-enabled jenkins
```

Check whether Jenkins is active:

```bash
sudo systemctl is-active jenkins
```

Check whether a process is listening on port 8080:

```bash
sudo ss -lntp | grep 8080
```

These checks help confirm that the Jenkins service is configured and listening for browser connections.

If Jenkins is not active, inspect its service logs:

```bash
sudo journalctl -u jenkins.service -n 50 --no-pager
```

## Step 13: Access Jenkins Through a Web Browser

1. Open the AWS EC2 dashboard.
2. Select the running Jenkins instance.
3. Copy its public IPv4 address.
4. Open a browser.
5. Enter the following address:

```text
http://<public-ipv4-address>:8080
```

Replace the placeholder with the actual public IP address.

The Jenkins Unlock page should appear.

If the page does not open, check:

- Whether the EC2 instance is running.
- Whether the Jenkins service is active.
- Whether port 8080 is allowed in the EC2 security group.
- Whether the browser URL contains `:8080`.
- Whether the server is listening on port 8080.

**Screenshot 15 – EC2 Public IP Address**

This screenshot shows the EC2 instance details used to identify the public IP address.

<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 30 17 PM" src="https://github.com/user-attachments/assets/3a705b41-ca60-4f43-9cb3-a648319bcd69" />

**Screenshot 16 – Jenkins Unlock Page**

This screenshot demonstrates that Jenkins is accessible through the browser and is waiting for the initial administrator password.

<img width="1532" height="986" alt="757628691-6cbad8d9-a609-4324-b908-ab40fd07cb24" src="https://github.com/user-attachments/assets/dada0e37-9ea7-4c45-900d-d9b7724bda55" />

## Step 14: Retrieve the Initial Administrator Password

During the first startup, Jenkins generates an initial administrator password.

The password is stored at:

```text
/var/lib/jenkins/secrets/initialAdminPassword
```

Retrieve it using:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the password and enter it on the Jenkins Unlock page.

Select **Continue**.

**Security note:** The initial administrator password is confidential. Do not include it in screenshots, reports, GitHub commits or shared documents.

**Screenshot 17 – Initial Administrator Password Retrieval**

This screenshot demonstrates the command used to retrieve the initial password from the Jenkins server.

![Screenshot 17 – Initial password retrieval](https://github.com/user-attachments/assets/ffe762b9-446e-4392-87f5-8bc7180ce292)

## Step 15: Install Suggested Plugins

After unlocking Jenkins, the Customize Jenkins page appears.

1. Select **Install suggested plugins**.
2. Jenkins begins downloading and installing the recommended plugins.
3. Wait for the installation process to finish.
4. Check that the plugin installation process completes successfully.

Suggested plugins provide commonly used Jenkins functionality and integrations.

Additional plugins can be installed later when required.

**Screenshot 18 – Customize Jenkins Page**

This screenshot shows the Jenkins plugin customization page and the suggested-plugin installation option.

![Screenshot 18 – Customize Jenkins](https://github.com/user-attachments/assets/bc2eaf3d-c407-4f12-9a8a-8c95f3b9a1a2)

**Screenshot 19 – Suggested Plugin Installation**

This screenshot demonstrates the plugin installation process.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/c954a5a7-57cc-4f3a-af7c-4756e2d9f229" />

## Step 16: Create the First Administrator User

After the suggested plugins are installed, Jenkins displays the administrator account creation page.

Enter the required details:

- Username.
- Password.
- Confirm password.
- Full name.
- Email address.

Select **Save and Continue**.

Use a strong password and keep the account details private.

**Screenshot 20 – Administrator User Creation**

This screenshot shows the form used to create the first Jenkins administrator account.

![Screenshot 20 – Administrator account](https://github.com/user-attachments/assets/ffe762b9-ca35-4640-a1c3-6c374e68f86a)

## Step 17: Configure the Jenkins URL

The next page displays the Jenkins URL configuration.

1. Review the Jenkins URL.
2. Confirm that it points to the correct server address.
3. Select **Save and Finish**.

The URL is important because integrations and notifications may use it to communicate with Jenkins.

Jenkins then displays:

```text
Jenkins is ready!
```

Select **Start using Jenkins**.

**Screenshot 21 – Jenkins URL Configuration**

This screenshot demonstrates the Jenkins URL configuration page.

![Screenshot 21 – Jenkins URL](https://github.com/user-attachments/assets/decc4fe9-446e-4392-87f5-8bc5695b1312)

**Screenshot 22 – Jenkins Setup Completion**

This screenshot shows the final setup completion page.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/73dc928c-77ef-4084-ac3b-7b606c8659b2" />

## Step 18: Open the Jenkins Dashboard

After completing the setup wizard, the Jenkins dashboard appears.

Explore the main sections:

- **New Item:** Creates a new job.
- **Build Queue:** Displays jobs waiting to execute.
- **Manage Jenkins:** Opens administration settings.
- **Build Executor Status:** Shows execution resources.
- **Job List:** Displays configured jobs.

The dashboard confirms that the initial Jenkins configuration has been completed.

**Screenshot 23 – Jenkins Dashboard**

This screenshot demonstrates the Jenkins dashboard after the initial setup.

![Screenshot 23 – Jenkins dashboard](https://github.com/user-attachments/assets/61dfe1dc-d86d-459d-8f48-3149d81e3af3)

## Step 19: Create a New Pipeline Job

A pipeline job is used to organize multiple automation stages into a single workflow.

1. From the Jenkins dashboard, select **New Item**.
2. Enter the job name:

```text
internship pipeline
```

3. Select **Pipeline** from the available job types.
4. Click **OK**.

Jenkins creates the new pipeline job and opens its configuration page.

**Screenshot 24 – New Pipeline Job**

This screenshot shows the New Item page where the pipeline job name and job type are selected.

![Screenshot 24 – Create pipeline job](https://github.com/user-attachments/assets/85a85323-534e-47d7-a233-117338af740e)

## Step 20: Configure the Pipeline Script

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/08d92966-21f7-42d1-926b-808d203c8c66" />

After creating the pipeline job:

1. Open the job configuration page.
2. Scroll down to the **Pipeline** section.
3. Select **Pipeline script** in the Definition option.
4. Enter the pipeline script.
5. Review the script for syntax errors.
6. Select **Save**.

For this introductory practical, the following basic pipeline can be used to demonstrate stage execution:

```groovy
pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                echo 'Git Checkout stage executed'
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage executed'
            }
        }

        stage('Test') {
            steps {
                echo 'Test stage executed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage executed'
            }
        }
    }
}
```

### Explanation of the Pipeline

| Stage | Purpose |
|---|---|
| Git Checkout | Represents the source-code retrieval stage |
| Build | Represents the application build stage |
| Test | Represents the automated testing stage |
| Deploy | Represents the application deployment stage |

The `agent any` instruction allows Jenkins to select an available agent for execution.

The `stages` section contains the individual stages of the pipeline.

The `steps` section contains the instructions executed inside each stage.

**Important:** This demonstration script uses `echo` commands only. Actual Git checkout, Maven build, testing and deployment require additional commands and project configuration.

**Screenshot 25 – Pipeline Configuration**

This screenshot shows the pipeline configuration page and the area where the pipeline script is entered.

![Screenshot 25 – Pipeline configuration](https://github.com/user-attachments/assets/a98d90d7-305a-4675-8e78-d060573b666b)

**Screenshot 26 – Pipeline Script**

This screenshot demonstrates the pipeline script entered in the Jenkins configuration.

<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 02 30 PM" src="https://github.com/user-attachments/assets/0bf76f99-4e5a-4c00-a946-4bb702d09a1d" />
<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 03 09 PM" src="https://github.com/user-attachments/assets/3d7ac353-686c-4514-94d4-5463a42d5bc0" />

## Step 21: Execute the Pipeline

After saving the pipeline configuration:

1. Open the `internship pipeline` job.
2. Select **Build Now**.
3. Jenkins adds the build to the execution queue.
4. Wait for the build to finish.
5. Check the build history.

Jenkins executes the stages in the order defined in the pipeline script.

**Screenshot 27 – Build Now**

This screenshot demonstrates the pipeline job page and the Build Now action used to start execution.

![Screenshot 27 – Build Now](https://github.com/user-attachments/assets/d6c2477e-30e9-4f6a-9257-6a20b0df7dc9)

## Step 22: Verify the Build Status

After the pipeline execution:

1. Open the pipeline job.
2. Locate the latest build in Build History.
3. Select the build number.
4. Review its result.

A successful pipeline is generally indicated by a blue or green success status, depending on the Jenkins interface and theme.

A failed build indicates that an error occurred during execution.

**Screenshot 28 – Build History and Status**

This screenshot shows the pipeline build history and the execution result.

![Screenshot 28 – Build status](https://github.com/user-attachments/assets/c239a687-135c-47d4-8f3b-251a89dc5c15)

## Step 23: View Console Output

Console Output provides detailed information about a Jenkins build.

To view it:

1. Open the completed pipeline build.
2. Select **Console Output**.
3. Review the execution messages.
4. Check the output of each stage.
5. Scroll to the bottom to identify the final result.

For a successful build, the output should contain:

```text
Finished: SUCCESS
```

If the output contains an error, identify the stage where it occurred and review the corresponding messages.

**Screenshot 29 – Pipeline Console Output**

This screenshot demonstrates the console output used to inspect the pipeline execution.

<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 04 10 PM" src="https://github.com/user-attachments/assets/246a4f57-bb83-482e-9cfd-a8c44a901cac" />

## Step 24: Install the Pipeline Stage View Plugin

Pipeline Stage View provides a visual representation of pipeline stages and their execution results.

Follow these steps:

1. Return to the Jenkins dashboard.
2. Select **Manage Jenkins**.
3. Open the **Plugins** section.
4. Select **Available plugins** if the interface provides that tab.
5. Search for:

```text
Pipeline Stage View
```

6. Select the plugin.
7. Choose the installation option displayed by Jenkins.
8. Wait for the installation to complete.
9. Restart Jenkins if the installation page requests it.

The plugin makes pipeline execution easier to understand by displaying stages and their statuses.

**Screenshot 30 – Manage Jenkins**

This screenshot demonstrates the Jenkins administration interface used to access plugin management.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/79d43980-9288-4908-a26a-780911c7af84" />

**Screenshot 31 – Plugin Management**

This screenshot shows the Jenkins plugin management interface.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/92c983a2-c452-499a-b107-5513b7cfef26" />

**Screenshot 32 – Pipeline Stage View Plugin**

This screenshot demonstrates the Pipeline Stage View plugin selection or installation process.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/58cbde28-430a-4c3b-a04c-5aebe2125630" />

**Screenshot 33 – Plugin Installation Result**

This screenshot shows the plugin installation result and the related Jenkins interface.

![Screenshot 33 – Plugin installation result](https://github.com/user-attachments/assets/d3bbcfe0-e840-44a3-a93e-2f0e8715e428)

## Step 25: View the Pipeline Stage Diagram

After installing the plugin:

1. Return to the Jenkins dashboard.
2. Open the `internship pipeline` job.
3. Locate the Stage View section.
4. Review the stages displayed in the pipeline.
5. Check the status of each stage.

The Stage View provides a graphical representation of the pipeline execution.

It helps users identify:

- Which stages were executed.
- Which stages completed successfully.
- Which stages failed.
- How the pipeline is organized.

**Screenshot 34 – Pipeline Stage View**

This screenshot demonstrates the pipeline stages displayed in Jenkins after installing the plugin.

![Screenshot 34 – Pipeline Stage View](https://github.com/user-attachments/assets/9f7b5ca7-1c1e-4a75-908e-7703aafbe24c)

**Screenshot 35 – Pipeline Execution Diagram**

This screenshot provides another view of the pipeline stages and their execution status.

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/7fa7b541-d988-48ec-ab74-077fafe23baa" />

---

# 14. Additional Practical Verification

The following commands are useful for checking Jenkins after installation.

### 14.1 Check Jenkins Service Status

```bash
sudo systemctl status jenkins
```

### 14.2 Start Jenkins

```bash
sudo systemctl start jenkins
```

### 14.3 Stop Jenkins

```bash
sudo systemctl stop jenkins
```

### 14.4 Restart Jenkins

```bash
sudo systemctl restart jenkins
```

### 14.5 Enable Jenkins at Startup

```bash
sudo systemctl enable jenkins
```

### 14.6 Check Jenkins Logs

```bash
sudo journalctl -u jenkins.service -n 50 --no-pager
```

### 14.7 Check the Jenkins Port

```bash
sudo ss -lntp | grep 8080
```

These commands help administrators monitor and troubleshoot the Jenkins service.

# 15. Common Errors and Troubleshooting

| Problem | Possible Reason | Solution |
|---|---|---|
| Java command not found | Java is not installed | Install a supported Java runtime and verify with `java -version` |
| Jenkins package not found | Repository was not added correctly | Check the Jenkins repository configuration and run `sudo apt update` |
| Jenkins service failed | Java or service configuration issue | Check `sudo journalctl -u jenkins.service -n 50 --no-pager` |
| Jenkins page not opening | Port 8080 is blocked | Check the EC2 security group and server listening port |
| SSH connection timeout | Network or security group configuration issue | Verify the public IP, instance status and port 22 access |
| Initial password not found | Incorrect file path or Jenkins setup issue | Check `/var/lib/jenkins/secrets/initialAdminPassword` |
| Plugin installation failed | Internet, repository or compatibility issue | Check network connectivity and Jenkins plugin status |
| Pipeline failed | Pipeline syntax or execution error | Review the build's Console Output |

## 16. Security Best Practices

Security is important when Jenkins is hosted on a cloud server.

- Restrict SSH access to trusted IP addresses.
- Restrict Jenkins port 8080 to approved users or networks.
- Use strong administrator credentials.
- Do not share the initial administrator password.
- Do not upload SSH private keys to GitHub.
- Avoid publishing passwords, tokens or cloud credentials in screenshots.
- Install plugins only when needed.
- Keep Jenkins and its plugins updated.
- Use appropriate user permissions.
- Use HTTPS and suitable access controls when exposing Jenkins beyond a private learning environment.

## 17. Practical Learning Outcomes

After completing this practical session, I understood how to:

1. Launch an AWS EC2 Ubuntu instance.
2. Configure the required network access.
3. Connect to a Linux server using SSH.
4. Set and verify a server hostname.
5. Update Ubuntu package repositories.
6. Install and verify Java.
7. Configure the Jenkins LTS package repository.
8. Install Jenkins through the Ubuntu package manager.
9. Start and enable the Jenkins system service.
10. Access Jenkins through a browser.
11. Retrieve the initial administrator password.
12. Install suggested plugins.
13. Create an administrator account.
14. Explore the Jenkins dashboard.
15. Create a basic pipeline job.
16. Execute and monitor a pipeline.
17. Read Jenkins console output.
18. Install and use Pipeline Stage View.

## 18. Conclusion

In this practical session, Jenkins was installed and configured on an AWS EC2 Ubuntu instance.

The EC2 instance was launched with the required configuration, and SSH was used to connect to the server. Java was installed as the runtime environment, and the official Jenkins LTS package repository was configured.

Jenkins was successfully installed, started and accessed through a web browser. The initial administrator setup was completed, and the Jenkins dashboard was explored.

A pipeline job named `internship pipeline` was created and executed. Its build status was verified using Build History and Console Output. Finally, the Pipeline Stage View plugin was installed to visualize the pipeline stages.

This practical provided a foundation for understanding Jenkins installation, configuration, job management and pipeline execution in a DevSecOps environment.

## 19. References

- [Official Jenkins Documentation – Linux Installation](https://www.jenkins.io/doc/book/installing/linux/)
- [Official Jenkins Documentation – Java Support Policy](https://www.jenkins.io/doc/administration/requirements/java/)
- [Official Jenkins Website](https://www.jenkins.io/)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)

---

**End of Day 19 Report**
