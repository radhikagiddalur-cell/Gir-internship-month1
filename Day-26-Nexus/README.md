# Day 26 – Nexus Repository Manager and Jenkins Integration

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Nexus Repository Manager and Jenkins Integration

---

# 1. Introduction to Nexus Repository Manager

Nexus Repository Manager is an artifact repository management tool used to store, organize, and distribute software components and build artifacts.

During software development, applications depend on different libraries and packages. Nexus provides a centralized location to manage these dependencies and store generated artifacts.

Nexus supports several repository formats, including:

- Maven
- Docker
- npm
- NuGet
- PyPI
- Raw repositories

It is commonly integrated with build automation tools such as Jenkins and Maven.

## 1.1 Types of Maven Repositories

### Maven Releases

A release repository stores stable versions of software artifacts.

Example:

`1.0.0`, `1.1.0`

### Maven Snapshots

A snapshot repository stores development versions of artifacts that may change during development.

Example:

`1.0-SNAPSHOT`

## 1.2 Objectives

- Understand Nexus Repository Manager.
- Install Nexus on an Ubuntu EC2 instance.
- Configure Nexus as a system service.
- Access the Nexus web interface.
- Configure Maven release and snapshot repositories.
- Configure Maven `pom.xml` and `settings.xml`.
- Deploy artifacts using Maven.
- Integrate Nexus with Jenkins.
- Configure Nexus credentials in Jenkins.
- Automate artifact deployment through a Jenkins pipeline.

---

# 2. Installing and Configuring Nexus on an EC2 Instance

## Step 1: Connect to the Ubuntu EC2 Instance

First, I opened the AWS Management Console and selected the EC2 instance where Nexus was to be installed.

I connected to the Ubuntu instance using SSH from the Mac Terminal.

Example:

```bash
ssh -i "Aws.pem" ubuntu@YOUR_EC2_PUBLIC_IP
```

After connecting, I moved to the `/opt` directory.

```bash
cd /opt
```

The `/opt` directory is commonly used for installing optional third-party software.

**Screenshot 01 – Connecting to the EC2 instance**

![Screenshot 01](./Day26_files/image001.png)

## Step 2: Update Ubuntu Packages

Before installing Nexus, I updated the package information.

```bash
sudo apt update
```

This command refreshes the package lists available from the configured repositories.

**Screenshot 02 – Updating Ubuntu packages**

![Screenshot 02](./Day26_files/image002.png)

## Step 3: Download the Nexus Archive

I downloaded the Nexus Repository Manager distribution archive from the official Sonatype download source.

The downloaded archive is a compressed `.tar.gz` file.

The download URL and Nexus version should match the distribution selected for the practical.

**Screenshot 03 – Downloading Nexus**

![Screenshot 03](./Day26_files/image003.png)

## Step 4: Verify the Downloaded Archive

After downloading the archive, I checked the contents of the `/opt` directory.

```bash
ls -lh
```

I verified that the Nexus archive was available before extracting it.

**Screenshot 04 – Checking the downloaded archive**

![Screenshot 04](./Day26_files/image004.png)

## Step 5: Extract the Nexus Archive

I extracted the downloaded archive using:

```bash
sudo tar -xzf nexus-*.tar.gz
```

This created the Nexus application directory.

I checked the extracted directory:

```bash
ls -l
```

**Screenshot 05 – Extracting Nexus**

![Screenshot 05](./Day26_files/image005.png)

## Step 6: Rename the Nexus Directory

To make the application path easier to manage, I renamed the extracted Nexus directory.

```bash
sudo mv nexus-* nexus
```

If the directory is already named `nexus`, this step is not required.

I verified the directory:

```bash
ls -l /opt
```

**Screenshot 06 – Renaming the Nexus directory**

![Screenshot 06](./Day26_files/image006.png)

## Step 7: Create a Dedicated Nexus User

I created a separate Linux user to run Nexus instead of running the application as the root user.

```bash
sudo adduser --system --group --home /opt/sonatype-work nexus
```

I assigned ownership of the Nexus application and data directories.

```bash
sudo chown -R nexus:nexus /opt/nexus
sudo chown -R nexus:nexus /opt/sonatype-work
```

A dedicated service account helps separate the application from other system processes.

**Screenshot 07 – Creating the Nexus service user**

![Screenshot 07](./Day26_files/image007.png)

## Step 8: Configure Nexus VM Options

I opened the Nexus VM options file.

```bash
sudo nano /opt/nexus/bin/nexus.vmoptions
```

I checked the configuration, including the data directory and JVM memory options.

Example data-directory setting:

```text
-Dkaraf.data=/opt/sonatype-work/nexus3
```

The memory settings should be suitable for the available EC2 instance resources. I saved the file after reviewing the configuration.

Save using:

- `Ctrl + O`
- Press `Enter`
- `Ctrl + X`

**Screenshot 08 – Editing Nexus VM options**

![Screenshot 08](./Day26_files/image008.png)

## Step 9: Configure Nexus to Run as the Service User

I opened the Nexus runtime configuration.

```bash
sudo nano /opt/nexus/bin/nexus.rc
```

I configured the service user:

```text
run_as_user="nexus"
```

This tells the Nexus startup script to run under the dedicated Nexus account.

**Screenshot 09 – Configuring the Nexus service user**

![Screenshot 09](./Day26_files/image009.png)

## Step 10: Create a systemd Service File

To manage Nexus through systemd, I created a service file.

```bash
sudo nano /etc/systemd/system/nexus.service
```

I added the following configuration:

```ini
[Unit]
Description=Nexus Repository Manager
After=network.target

[Service]
Type=forking
LimitNOFILE=65536
User=nexus
Group=nexus
ExecStart=/opt/nexus/bin/nexus start
ExecStop=/opt/nexus/bin/nexus stop
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

The service file defines how systemd starts, stops, and monitors Nexus.

**Screenshot 10 – Creating the Nexus service file**

![Screenshot 10](./Day26_files/image010.png)

## Step 11: Save and Reload the Service Configuration

I saved the service file and reloaded systemd.

```bash
sudo systemctl daemon-reload
```

I enabled Nexus to start automatically when the EC2 instance boots.

```bash
sudo systemctl enable nexus
```

**Screenshot 11 – Reloading systemd and enabling Nexus**

![Screenshot 11](./Day26_files/image011.png)

## Step 12: Start and Check the Nexus Service

I started Nexus using:

```bash
sudo systemctl start nexus
```

I checked the service status:

```bash
sudo systemctl status nexus
```

When Nexus starts correctly, the service should show:

`active (running)`

I also checked the service logs when required:

```bash
sudo journalctl -u nexus -n 100 --no-pager
```

Nexus startup may take some time, depending on the EC2 instance resources.

**Screenshot 12 – Starting and checking Nexus**

![Screenshot 12](./Day26_files/image012.png)

## Step 13: Configure the EC2 Security Group

To access the Nexus web interface, I checked the EC2 security group configuration.

Nexus commonly uses port `8081` for its web interface.

I ensured that inbound TCP access to port `8081` was restricted to the trusted source IP address or network used for the practical.

I avoided opening the management interface to all internet traffic.

**Screenshot 13 – EC2 security group configuration**

![Screenshot 13](./Day26_files/image013.png)

## Step 14: Open the Nexus Web Interface

After starting Nexus, I opened a browser and entered:

```text
http://YOUR_EC2_PUBLIC_IP:8081
```

The Nexus login page appeared after the application completed startup.

**Screenshot 14 – Nexus login page**

![Screenshot 14](./Day26_files/image014.png)

## Step 15: Retrieve the Initial Admin Password

For the first login, Nexus generates an initial administrator password on the server.

I retrieved it using:

```bash
sudo cat /opt/sonatype-work/nexus3/admin.password
```

I used the username:

`admin`

The initial password was entered into the Nexus login page.

The password should be kept private and must not be uploaded to GitHub.

**Screenshot 15 – Retrieving the initial admin password**

![Screenshot 15](./Day26_files/image015.png)

## Step 16: Complete the Initial Setup

After the first login, I completed the initial configuration.

I created a new administrator password and reviewed the anonymous-access setting.

Anonymous access should only be enabled when it is appropriate for the repository's security requirements.

**Screenshot 16 – Changing the administrator password**

![Screenshot 16](./Day26_files/image016.png)

**Screenshot 17 – Completing the initial setup**

![Screenshot 17](./Day26_files/image017.png)

## Step 17: Open the Browse Section

After completing the setup, I opened the **Browse** section.

The Browse section displays the repositories configured in Nexus.

I reviewed the available Maven repositories.

**Screenshot 18 – Nexus Browse section**

![Screenshot 18](./Day26_files/image018.png)

## Step 18: Check Maven Release and Snapshot Repositories

I checked the Maven repositories in Nexus.

The required repository types were:

- `maven-releases`
- `maven-snapshots`

The release repository is used for stable application versions, while the snapshot repository is used for development versions.

If these repositories are not available, they must be created using the appropriate Maven hosted repository configuration.

**Screenshot 19 – Maven repositories in Nexus**

![Screenshot 19](./Day26_files/image019.png)

**Screenshot 20 – Repository configuration**

![Screenshot 20](./Day26_files/image020.png)

---

# 3. Maven Configuration for Nexus Deployment

## Step 19: Update the Project pom.xml

I opened the Maven project's `pom.xml` file.

I added the `distributionManagement` configuration to specify where Maven should upload release and snapshot artifacts.

Example:

```xml
<distributionManagement>
    <repository>
        <id>nexus-releases</id>
        <url>http://YOUR_EC2_PRIVATE_OR_PUBLIC_IP:8081/repository/maven-releases/</url>
    </repository>

    <snapshotRepository>
        <id>nexus-snapshots</id>
        <url>http://YOUR_EC2_PRIVATE_OR_PUBLIC_IP:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

The repository IDs must match the corresponding server IDs configured in Maven `settings.xml`.

For a production environment, use HTTPS and a trusted network connection.

**Screenshot 21 – Updating pom.xml**

![Screenshot 21](./Day26_files/image021.png)

## Step 20: Configure Maven settings.xml

Maven uses the `settings.xml` file to store repository authentication details.

The file is normally located at:

```text
~/.m2/settings.xml
```

I opened or created the file:

```bash
mkdir -p ~/.m2
nano ~/.m2/settings.xml
```

Example configuration:

```xml
<settings>
    <servers>
        <server>
            <id>nexus-releases</id>
            <username>YOUR_NEXUS_USERNAME</username>
            <password>YOUR_NEXUS_PASSWORD</password>
        </server>

        <server>
            <id>nexus-snapshots</id>
            <username>YOUR_NEXUS_USERNAME</username>
            <password>YOUR_NEXUS_PASSWORD</password>
        </server>
    </servers>
</settings>
```

I replaced the placeholders with the appropriate Nexus authentication details.

**Important:** Do not commit real Nexus passwords or credentials to a public GitHub repository.

**Screenshot 22 – Configuring Maven settings.xml**

![Screenshot 22](./Day26_files/image022.png)

**Screenshot 23 – Adding Maven server credentials**

![Screenshot 23](./Day26_files/image023.png)

## Step 21: Verify Maven Configuration

After saving the Maven settings file, I checked that it was present.

```bash
ls -l ~/.m2/settings.xml
```

I also verified that the repository IDs in `pom.xml` matched the server IDs in `settings.xml`.

**Screenshot 24 – Verifying Maven settings**

![Screenshot 24](./Day26_files/image024.png)

## Step 22: Build and Deploy the Maven Project

I moved to the Maven project directory.

```bash
cd /path/to/your/maven-project
```

I executed:

```bash
mvn clean deploy
```

This command:

1. Removes the previous build output.
2. Compiles the application.
3. Runs the configured test lifecycle.
4. Packages the application.
5. Uploads the generated artifact to the configured Nexus repository.

**Screenshot 25 – Running Maven clean deploy**

![Screenshot 25](./Day26_files/image025.png)

## Step 23: Verify the Maven Deployment Output

After executing the Maven command, I checked the terminal output.

A successful deployment should show a successful build result and an upload operation to the configured Nexus repository.

If the deployment fails, I checked the error message to identify whether it was caused by authentication, repository configuration, connectivity, or build issues.

**Screenshot 26 – Maven deployment output**

![Screenshot 26](./Day26_files/image026.png)

## Step 24: Verify the Deployed Artifact in Nexus

I returned to the Nexus web interface.

I opened the `maven-releases` or `maven-snapshots` repository, depending on the project version.

I checked whether the generated artifact and its version were available.

**Screenshot 27 – Maven build result**

![Screenshot 27](./Day26_files/image027.png)

**Screenshot 28 – Artifact available in Nexus**

![Screenshot 28](./Day26_files/image028.png)

---

# 4. Nexus Repository Manager Integration with Jenkins

## Step 25: Check the Jenkins Service

I connected to the Jenkins EC2 instance and checked the Jenkins service status.

```bash
sudo systemctl status jenkins
```

If Jenkins is not running, I checked its service logs before attempting to restart it.

```bash
sudo journalctl -u jenkins -n 100 --no-pager
```

**Screenshot 29 – Checking Jenkins service status**

![Screenshot 29](./Day26_files/image029.png)

## Step 26: Open the Jenkins Dashboard

I opened the Jenkins web interface using the Jenkins EC2 public address and configured port.

Example:

```text
http://YOUR_JENKINS_PUBLIC_IP:8080
```

I logged in using my Jenkins account.

**Screenshot 30 – Jenkins dashboard**

![Screenshot 30](./Day26_files/image030.png)

## Step 27: Create a New Jenkins Pipeline Job

I selected **New Item** from the Jenkins dashboard.

I entered a suitable job name and selected **Pipeline** as the job type.

I clicked OK to create the job.

**Screenshot 31 – Creating a Jenkins Pipeline job**

![Screenshot 31](./Day26_files/image031.png)

## Step 28: Add Nexus Credentials to Jenkins

To allow Jenkins to authenticate with Nexus, I opened:

**Manage Jenkins → Credentials**

I selected the appropriate credentials store and clicked **Add Credentials**.

I selected **Username with password** and entered:

| Field | Configuration |
|---|---|
| Kind | Username with password |
| Username | Nexus username |
| Password | Nexus password |
| ID | `nexus-credentials-id` |
| Description | Nexus Repository Credentials |

I saved the credentials.

The ID is used by the Jenkins pipeline to access the stored authentication details.

**Screenshot 32 – Opening Jenkins Credentials**

![Screenshot 32](./Day26_files/image032.png)

**Screenshot 33 – Adding Nexus credentials**

![Screenshot 33](./Day26_files/image033.png)

**Screenshot 34 – Selecting credential type**

![Screenshot 34](./Day26_files/image034.png)

**Screenshot 35 – Saving Nexus credentials**

![Screenshot 35](./Day26_files/image035.png)

## Step 29: Configure JDK and Maven Tools

I opened:

**Manage Jenkins → Tools**

I checked the configured JDK and Maven installations.

The names used in the pipeline must match the names configured in Jenkins.

Example:

| Tool | Example installation name |
|---|---|
| JDK | `jdk25` |
| Maven | `m1` |

I saved the tool configuration.

**Screenshot 36 – Opening Jenkins Tools**

![Screenshot 36](./Day26_files/image036.png)

**Screenshot 37 – JDK configuration**

![Screenshot 37](./Day26_files/image037.png)

**Screenshot 38 – Maven configuration**

![Screenshot 38](./Day26_files/image038.png)

**Screenshot 39 – Saving Jenkins tool configuration**

![Screenshot 39](./Day26_files/image039.png)

## Step 30: Configure the Maven Project for Jenkins Deployment

Before configuring the pipeline, I checked the Maven project's `pom.xml`.

It must contain the `distributionManagement` section with the correct Nexus release and snapshot repository URLs.

The repository IDs must match the IDs used in the Maven settings configuration.

The Jenkins agent must also have access to the Nexus server through the configured network.

**Screenshot 40 – Maven project repository configuration**

![Screenshot 40](./Day26_files/image040.png)

## Step 31: Add the Jenkins Pipeline Script

I opened the Pipeline section in the Jenkins job configuration.

I selected **Pipeline script** and added a Declarative Pipeline.

The following example checks out the source code, builds the project, and deploys the artifact to Nexus.

```groovy
pipeline {
    agent any

    tools {
        jdk 'jdk25'
        maven 'm1'
    }

    environment {
        NEXUS_CREDENTIALS = 'nexus-credentials-id'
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

        stage('Deploy to Nexus') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-credentials-id',
                        usernameVariable: 'NEXUS_USER',
                        passwordVariable: 'NEXUS_PASSWORD'
                    )
                ]) {
                    sh '''
                        mkdir -p ~/.m2

                        cat > ~/.m2/settings.xml <<EOF
<settings>
    <servers>
        <server>
            <id>nexus-releases</id>
            <username>${NEXUS_USER}</username>
            <password>${NEXUS_PASSWORD}</password>
        </server>
        <server>
            <id>nexus-snapshots</id>
            <username>${NEXUS_USER}</username>
            <password>${NEXUS_PASSWORD}</password>
        </server>
    </servers>
</settings>
EOF

                        mvn -s ~/.m2/settings.xml clean deploy
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'Nexus deployment pipeline execution completed.'
        }

        success {
            echo 'Artifact deployment completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check the Jenkins Console Output.'
        }
    }
}
```

**Important configuration requirements:**

- The Jenkins credential ID must be `nexus-credentials-id`, or the script must be updated to match the actual ID.
- The Maven tool names must match the Jenkins Tools configuration.
- The `pom.xml` must contain the matching repository IDs `nexus-releases` and `nexus-snapshots`.
- The Nexus URLs must be reachable from the Jenkins build agent.
- The example assumes the Jenkins agent can create and use its own Maven settings file.
- The example uses a public repository for source checkout. If your repository is private, configure Git credentials separately.

**Screenshot 41 – Entering the Jenkins Pipeline script**

![Screenshot 41](./Day26_files/image041.png)

**Screenshot 42 – Pipeline checkout and build stages**

![Screenshot 42](./Day26_files/image042.png)

**Screenshot 43 – Nexus deployment stage**

![Screenshot 43](./Day26_files/image043.png)

## Step 32: Save the Pipeline Configuration

After entering the pipeline script, I reviewed the configuration.

I selected **Apply** and then **Save**.

**Screenshot 44 – Saving Jenkins Pipeline configuration**

![Screenshot 44](./Day26_files/image044.png)

## Step 33: Execute the Jenkins Pipeline

I opened the Jenkins job and selected **Build Now**.

Jenkins started the pipeline and executed the configured stages.

I opened the Console Output to monitor the execution and identify any errors.

**Screenshot 45 – Running the Jenkins pipeline**

![Screenshot 45](./Day26_files/image045.png)

## Step 34: Verify the Jenkins Pipeline Result

I checked the Jenkins build status and reviewed the pipeline logs.

The important stages to verify were:

1. Git Checkout
2. Build
3. Deploy to Nexus

A successful deployment should show a successful Maven build and an uploaded artifact in Nexus.

If a stage fails, the Console Output should be checked before repeating the build.

---

# 5. Troubleshooting

## Problem 1: Nexus service fails to start

Check the service status:

```bash
sudo systemctl status nexus
```

Check systemd logs:

```bash
sudo journalctl -u nexus -n 100 --no-pager
```

Check the Nexus application logs:

```bash
sudo find /opt/sonatype-work/nexus3/log -maxdepth 1 -type f -ls
```

Possible causes include:

- Incorrect file permissions.
- Incorrect service user.
- Java or memory configuration issues.
- Incorrect Nexus installation path.
- Insufficient EC2 memory or disk space.

Verify ownership:

```bash
sudo chown -R nexus:nexus /opt/nexus
sudo chown -R nexus:nexus /opt/sonatype-work
```

## Problem 2: Nexus web page is not opening

Check whether the service is running:

```bash
sudo systemctl status nexus
```

Check whether port 8081 is listening:

```bash
sudo ss -lntp | grep 8081
```

Also verify the EC2 security group and network access.

## Problem 3: Maven deployment authentication failure

Check that:

- The Nexus username is correct.
- The Nexus password is correct.
- The repository exists.
- The repository ID in `pom.xml` matches the server ID in `settings.xml`.
- The Nexus account has permission to upload artifacts.

## Problem 4: Jenkins pipeline fails during deployment

Open:

**Jenkins → Job → Build Number → Console Output**

Check for:

- Incorrect Nexus URL.
- Invalid credentials ID.
- Maven tool configuration problems.
- Network connectivity issues.
- Incorrect `distributionManagement` configuration.
- Missing project version or Maven build configuration.

---

# 6. Learning Outcomes

After completing this practical session, I learned:

1. The purpose of Nexus Repository Manager.
2. How to install Nexus on an Ubuntu EC2 instance.
3. How to configure Nexus as a systemd service.
4. How to access the Nexus web interface.
5. How to configure release and snapshot repositories.
6. How to configure Maven `pom.xml`.
7. How to configure Maven `settings.xml`.
8. How to deploy Maven artifacts using `mvn clean deploy`.
9. How to verify artifacts in Nexus.
10. How to configure Nexus credentials in Jenkins.
11. How to configure Maven and JDK tools in Jenkins.
12. How to integrate Nexus with a Jenkins pipeline.
13. How to identify common Nexus and Jenkins deployment errors.

---

# 7. Result

Nexus Repository Manager was configured on an Ubuntu EC2 instance, and Maven repository settings were prepared for artifact deployment.

Jenkins was configured with the required Maven and JDK tools and Nexus credentials. A pipeline was prepared to automate source-code checkout, application building, and artifact deployment to Nexus.

The final deployment result should be verified through both the Jenkins Console Output and the Nexus Browse section.

# 8. Conclusion

In this practical session, I learned how Nexus Repository Manager is used to store and manage software artifacts.

I also understood how Maven communicates with Nexus through `pom.xml` and `settings.xml`, and how Jenkins can automate the artifact deployment process using a pipeline.

This practical helped me understand the integration of Jenkins, Maven, Nexus, and AWS EC2 in a DevSecOps CI/CD workflow.

**End of Day 26 Report**
