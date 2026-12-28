# Day 19 · Jenkins Installation & Setup

**Name:** Gangula Aashritha  
**Student ID:** [Enter your correct Student ID]  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  

---

## 1. Introduction

In this session, we learned how to install and configure Jenkins on an Ubuntu-based AWS EC2 instance.

Jenkins is an automation server used to automate repeated software development tasks. It helps teams build, test and deliver applications more efficiently.

In this practical, we prepared an EC2 instance, installed Java and Jenkins, started the Jenkins service, opened the Jenkins dashboard in a browser and completed the initial setup.

## 2. What is Jenkins?

Jenkins is an open-source automation server. It is commonly used in Continuous Integration and Continuous Delivery (CI/CD).

In simple words, Jenkins can automatically perform tasks such as:

- Downloading source code from a Git repository.
- Building an application.
- Running test cases.
- Creating application packages.
- Supporting deployment workflows.

## 3. What is CI/CD?

- **Continuous Integration (CI):** Developers regularly combine code changes into a shared repository. Automated builds and tests help identify problems early.
- **Continuous Delivery/Deployment (CD):** After the application is built and tested, the delivery process can be automated so that the application is ready for release or deployment.

## 4. Jenkins Architecture – Basic Components

- **Jenkins Controller:** The main Jenkins service. It provides the dashboard, stores job configuration and coordinates work.
- **Agent/Node:** A machine that can execute tasks assigned by the controller.
- **Job/Project:** A task configured in Jenkins.
- **Build:** One execution of a job.
- **Plugin:** An extension that adds functionality to Jenkins.

## 5. Requirements

For this practical, the following were required:

- An AWS account with permission to create and manage an EC2 instance.
- An Ubuntu EC2 instance.
- SSH access to the instance.
- Java 21 or a later Java version supported by the installed Jenkins release.
- An internet connection.
- A web browser to open the Jenkins dashboard.

> **Note:** The commands below are for Ubuntu. The screenshots in the `Images` folder should be your own screenshots from the practical. Replace each screenshot placeholder with the matching image.

---

# 6. Practical Implementation – Jenkins Installation & Setup

## Step 1 – Open the AWS Management Console

First, we opened the AWS Management Console and signed in to our account.

From the AWS console, we searched for **EC2** and opened the EC2 dashboard. EC2 is the AWS service used to create and manage virtual servers.

**Screenshot 01 – AWS Console and EC2 Dashboard**

![AWS Console and EC2 Dashboard](Images/01-aws-ec2-dashboard.png)

## Step 2 – Launch an Ubuntu EC2 Instance

Inside the EC2 dashboard, we selected **Launch instance**.

We entered an instance name, selected an Ubuntu Server AMI, chose an instance type suitable for the lab, selected or created a key pair, and reviewed the network settings.

We configured the security group to allow:
- **SSH – TCP 22:** Only from the trusted IP address/network used to connect to the instance.
- **Custom TCP – 8080:** Only from the trusted IP address/network used to open the Jenkins dashboard.

Port `8080` is the default Jenkins web interface port. Avoid opening administrative services to everyone unless there is a specific, approved reason.

After reviewing the settings, we launched the instance and waited until its status checks completed.

**Screenshot 02 – Launch Instance Configuration**

![Launch Instance Configuration](Images/02-launch-instance.png)

**Screenshot 03 – Running EC2 Instance**

![Running EC2 Instance](Images/03-running-instance.png)

## Step 3 – Connect to the EC2 Instance from Mac Terminal

After the instance was running, we copied its Public IPv4 address.

On the Mac, we opened Terminal and moved to the folder containing the downloaded `.pem` key file. For example:

```bash
cd ~/Downloads
```

We set the correct permission on the private key:

```bash
chmod 400 "your-key.pem"
```

Then we connected to the Ubuntu instance. Replace the key name and public DNS/IP with the values shown in your AWS console:

```bash
ssh -i "your-key.pem" ubuntu@<EC2-Public-IP>
```

If the connection is successful, the terminal displays the Ubuntu login message and a prompt for the `ubuntu` user.

**Screenshot 04 – SSH Connection to Ubuntu EC2**

![SSH Connection](Images/04-ssh-connection.png)

## Step 4 – Update Ubuntu Packages

After connecting to the EC2 instance, we updated the package list:

```bash
sudo apt update
```

This command refreshes the list of available software packages from the configured Ubuntu repositories.

We can also install available updates with:

```bash
sudo apt upgrade -y
```

**Screenshot 05 – Ubuntu Package Update**

![Ubuntu Package Update](Images/05-apt-update.png)

## Step 5 – Check Whether Java Is Installed

Jenkins requires a supported Java runtime to start.

We checked the Java version:

```bash
java -version
```

If Java is not installed or the version is not supported by the Jenkins release, we install a supported version before installing Jenkins.

**Screenshot 06 – Java Version Check**

![Java Version Check](Images/06-java-version.png)

## Step 6 – Install Java 21

For the Ubuntu setup in this guide, we installed OpenJDK 21 and Fontconfig:

```bash
sudo apt install fontconfig openjdk-21-jre -y
```

After installation, we checked the Java version again:

```bash
java -version
```

The output should show an OpenJDK 21 runtime. The exact patch version may differ depending on the package repository.

**Why is Java needed?**

Jenkins runs on Java. Installing a supported Java runtime first helps prevent Jenkins startup problems caused by a missing or incompatible Java version.

**Screenshot 07 – Java Installation and Verification**

![Java Installation](Images/07-java-installation.png)

## Step 7 – Add the Official Jenkins LTS Repository

Next, we added the official Jenkins Long-Term Support (LTS) package repository.

First, we downloaded the current Jenkins repository signing key:

```bash
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

Then, we added the Jenkins LTS repository:

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

**What does this do?**

- The signing key helps the package manager verify packages from the Jenkins repository.
- The repository entry tells Ubuntu where to find Jenkins LTS packages.
- LTS means Long-Term Support and is intended to provide a stable release line.

**Screenshot 08 – Jenkins Repository Configuration**

![Jenkins Repository Configuration](Images/08-jenkins-repository.png)

## Step 8 – Update the Package List and Install Jenkins

After adding the repository, we refreshed the package list:

```bash
sudo apt update
```

Then, we installed Jenkins:

```bash
sudo apt install jenkins -y
```

Ubuntu downloaded and installed Jenkins and created the Jenkins service and system user.

**Screenshot 09 – Jenkins Package Installation**

![Jenkins Installation](Images/09-jenkins-installation.png)

## Step 9 – Start and Enable the Jenkins Service

We started the Jenkins service:

```bash
sudo systemctl start jenkins
```

To make Jenkins start automatically when the server reboots, we enabled the service:

```bash
sudo systemctl enable jenkins
```

We checked the service status:

```bash
sudo systemctl status jenkins
```

When Jenkins is running correctly, the status should show:

```text
Active: active (running)
```

Press `q` to exit the status screen.

**Screenshot 10 – Jenkins Service Status**

![Jenkins Service Status](Images/10-jenkins-service-status.png)

## Step 10 – Allow Access to Jenkins on Port 8080

Jenkins normally listens on TCP port `8080`.

In the EC2 console, we opened the security group attached to the instance and checked the inbound rules. We ensured that a TCP rule for port `8080` allowed access from the trusted IP address/network used for the practical.

We did not need to expose SSH or Jenkins administration to all internet addresses.

**Screenshot 11 – EC2 Security Group Inbound Rules**

![Security Group Rules](Images/11-security-group-rules.png)

## Step 11 – Open the Jenkins Dashboard

We copied the Public IPv4 address of the EC2 instance and opened the following address in a browser:

```text
http://<EC2-Public-IP>:8080
```

The Jenkins initial setup page appeared.

If the page does not open, check that:
- The EC2 instance is running.
- The Jenkins service is active.
- The security group allows TCP port `8080` from your current trusted IP address.
- The public IP address is correct.

**Screenshot 12 – Jenkins Unlock Page**

![Jenkins Unlock Page](Images/12-jenkins-unlock-page.png)

## Step 12 – Retrieve the Initial Administrator Password

To unlock Jenkins, we returned to the EC2 terminal and ran:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

The command displayed the initial administrator password.

We copied the password and pasted it into the **Administrator password** field on the Jenkins Unlock page.

> **Security note:** The initial password is private. Do not add it to GitHub, screenshots, README files or public messages. If a screenshot contains the password, blur or crop it before uploading.

**Screenshot 13 – Initial Administrator Password Command**

![Initial Password Command](Images/13-initial-admin-password.png)

## Step 13 – Install the Suggested Plugins

After unlocking Jenkins, the setup wizard displayed plugin installation options.

We selected **Install suggested plugins**. Jenkins downloaded and installed the commonly used plugins.

Plugins extend Jenkins with additional features, such as source control integration, pipeline support and build tools.

We waited until the installation process completed.

**Screenshot 14 – Suggested Plugin Installation**

![Suggested Plugins](Images/14-suggested-plugins.png)

## Step 14 – Create the First Administrator User

After plugin installation, Jenkins asked us to create the first administrator account.

We entered the required account details and saved them.

This account is used to sign in to the Jenkins dashboard. We kept the password private and did not include it in the repository.

**Screenshot 15 – Create Administrator User**

![Create Administrator User](Images/15-create-admin-user.png)

## Step 15 – Complete the Jenkins URL Configuration

The setup wizard displayed the Jenkins URL configuration page.

We reviewed the Jenkins URL and confirmed the address used to access the server. For this EC2 practical, the address follows this format:

```text
http://<EC2-Public-IP>:8080/
```

The actual address depends on the public IP assigned to the instance. If the public IP changes after stopping and starting an instance, the URL may also change unless a stable address is configured.

We saved the configuration to complete the setup.

**Screenshot 16 – Jenkins URL Configuration**

![Jenkins URL Configuration](Images/16-jenkins-url.png)

## Step 16 – Open the Jenkins Dashboard

After completing the setup wizard, Jenkins opened the main dashboard.

From the dashboard, we could create jobs, configure pipelines, manage plugins and access Jenkins settings.

This confirmed that Jenkins was installed and the initial configuration was completed.

**Screenshot 17 – Jenkins Dashboard**

![Jenkins Dashboard](Images/17-jenkins-dashboard.png)

## Step 17 – Verify Jenkins from the Terminal

Finally, we returned to the EC2 terminal and checked the service again:

```bash
sudo systemctl status jenkins
```

We also checked whether Jenkins was listening on port `8080`:

```bash
sudo ss -lntp | grep 8080
```

These checks helped us verify that the Jenkins service was running and listening for browser connections.

**Screenshot 18 – Final Jenkins Verification**

![Final Jenkins Verification](Images/18-final-verification.png)

---

## 7. Common Problems and Basic Troubleshooting

### Problem 1 – Jenkins service is not running

Check the service:

```bash
sudo systemctl status jenkins
```

View recent service logs:

```bash
sudo journalctl -u jenkins --no-pager -n 50
```

The logs can help identify Java, configuration or startup errors.

### Problem 2 – Jenkins page is not opening

Check the following:

1. Confirm that the EC2 instance is running.
2. Confirm that Jenkins is active using `sudo systemctl status jenkins`.
3. Confirm that the EC2 security group allows TCP port `8080` from your trusted IP address.
4. Confirm that the browser URL uses the correct public IP and port.

### Problem 3 – Java is missing or incompatible

Check the installed Java version:

```bash
java -version
```

Install a Java version supported by the Jenkins release if required. The official Jenkins installation guide lists the current requirements.

### Problem 4 – Port 8080 is already in use

Check which process is listening on port `8080`:

```bash
sudo ss -lntp | grep 8080
```

Do not stop an unknown process. Identify the service first and choose an available port if a port change is required.

---

## 8. Important Jenkins Commands

| Command | Purpose |
|---|---|
| `java -version` | Checks the Java runtime version |
| `sudo apt update` | Refreshes Ubuntu package information |
| `sudo apt install jenkins -y` | Installs Jenkins |
| `sudo systemctl start jenkins` | Starts Jenkins |
| `sudo systemctl stop jenkins` | Stops Jenkins |
| `sudo systemctl restart jenkins` | Restarts Jenkins |
| `sudo systemctl enable jenkins` | Enables Jenkins at system startup |
| `sudo systemctl status jenkins` | Checks Jenkins service status |
| `sudo journalctl -u jenkins --no-pager -n 50` | Displays recent Jenkins service logs |
| `sudo cat /var/lib/jenkins/secrets/initialAdminPassword` | Displays the initial setup password |

## 9. Important Jenkins Locations

- `/var/lib/jenkins` – Jenkins home directory, containing Jenkins data and configuration.
- `/var/lib/jenkins/secrets/` – Directory containing Jenkins secret files.
- `/var/log/` – System log directory. On systemd-based Ubuntu installations, Jenkins service logs can be viewed using `journalctl`.
- `/usr/share/java/` – A common location for Java-related system files; the exact Jenkins package layout can vary.

## 10. What We Learned

Through this practical, we learned how to:

- Launch and connect to an Ubuntu EC2 instance.
- Update Ubuntu packages.
- Install and verify Java.
- Add the official Jenkins LTS repository.
- Install Jenkins on Ubuntu.
- Start, enable and check the Jenkins service.
- Configure network access to port `8080`.
- Unlock Jenkins using the initial administrator password.
- Install suggested plugins.
- Create the first administrator user.
- Complete the initial setup and open the Jenkins dashboard.
- Perform basic troubleshooting using service status and logs.

## 11. Conclusion

In this practical, we installed Jenkins on an Ubuntu EC2 instance and completed its initial configuration. We first prepared the server and installed a supported Java runtime. Then, we added the official Jenkins LTS repository, installed Jenkins and started the service.

After configuring access to port `8080`, we opened Jenkins in the browser, unlocked it using the initial administrator password, installed suggested plugins and created the administrator account.

Finally, we verified that the Jenkins service was running and that the dashboard was accessible. This practical gave us the basic knowledge required to use Jenkins for automation and future CI/CD pipeline activities.

---

## 12. References

- [Official Jenkins Linux Installation Guide](https://www.jenkins.io/doc/book/installing/linux/)
- [Official Jenkins Download Page](https://www.jenkins.io/download/)
- [Jenkins Repository Signing Key Update](https://www.jenkins.io/blog/2025/12/23/repository-signing-keys-changing/)

---

## Screenshot Checklist

Add your own practical screenshots to the `Images` folder using these exact filenames:

1. `01-aws-ec2-dashboard.png`
2. `02-launch-instance.png`
3. `03-running-instance.png`
4. `04-ssh-connection.png`
5. `05-apt-update.png`
6. `06-java-version.png`
7. `07-java-installation.png`
8. `08-jenkins-repository.png`
9. `09-jenkins-installation.png`
10. `10-jenkins-service-status.png`
11. `11-security-group-rules.png`
12. `12-jenkins-unlock-page.png`
13. `13-initial-admin-password.png`
14. `14-suggested-plugins.png`
15. `15-create-admin-user.png`
16. `16-jenkins-url.png`
17. `17-jenkins-dashboard.png`
18. `18-final-verification.png`

**Before pushing to GitHub:** Replace the Student ID placeholder, add your own screenshots, and make sure no passwords, private keys, tokens or other credentials are visible.
