# Day 26 – Nexus Repository Manager and Jenkins Integration

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Nexus Repository Manager and Jenkins Integration

---

## 1. Introduction to Nexus

Nexus Repository Manager is an artifact repository manager used to store, organize, and distribute software components and build artifacts. It can store packages such as JAR files, WAR files, and other supported formats.

Nexus helps development teams share build outputs and manage dependencies from a central location. It can be integrated with Jenkins to automate the process of building an application and deploying its artifacts.

Maven commonly uses two types of hosted repositories:

- **Maven Releases:** Stores stable, versioned release artifacts.
- **Maven Snapshots:** Stores development artifacts that may be updated frequently.

## 2. Objectives

- Install and start Nexus Repository Manager on an EC2 instance.
- Complete the initial Nexus web setup.
- Identify the Maven release and snapshot repositories.
- Configure Maven deployment using `pom.xml` and `settings.xml`.
- Deploy a Maven artifact to Nexus.
- Add Nexus credentials and tool configuration in Jenkins.
- Create and run a Jenkins pipeline for automated deployment.

## 3. Installing and Configuring Nexus on an EC2 Instance

### Step 1: Connect to the EC2 instance

1. Open the AWS Management Console.
2. Navigate to **EC2 → Instances**.
3. Select the EC2 instance on which Nexus will be installed.
4. Connect through SSH using the correct username and private key.
5. Move to the `/opt` directory:

```bash
cd /opt
```

The `/opt` directory is commonly used for optional third-party application software.

**Screenshot:** Add your EC2 connection and `/opt` directory screenshot here.

### Step 2: Download the Nexus archive

Download the Nexus Repository Manager distribution archive from the official Sonatype download source. Use the download URL and version selected for your practical.

Example command pattern:

```bash
sudo wget -O nexus.tar.gz "<NEXUS_DOWNLOAD_URL>"
```

Replace the placeholder with the actual download URL. Do not copy the placeholder command without adding a valid URL.

**Screenshot:** Add the Nexus download screenshot here.

### Step 3: Verify the downloaded archive

List the downloaded file and check that it exists and has a non-zero size:

```bash
ls -lh nexus.tar.gz
```

If a checksum is provided by the download source, verify it before extracting the archive.

**Screenshot:** Add the downloaded archive verification screenshot here.

### Step 4: Extract the archive

Extract the downloaded `.tar.gz` file:

```bash
sudo tar -xvzf nexus.tar.gz
```

The extracted directory name depends on the Nexus version downloaded.

**Screenshot:** Add the archive extraction screenshot here.

### Step 5: Rename the extracted directory

Rename the extracted Nexus directory to a stable path. First check the exact extracted directory name using `ls`, then use the matching name in the command.

Example:

```bash
sudo mv nexus-<version> nexus
```

The resulting installation path in this practical is `/opt/nexus`.

**Screenshot:** Add the renamed Nexus directory screenshot here.

### Step 6: Create a dedicated Nexus service user

Create a separate operating-system user to run Nexus rather than running the application as root.

Example:

```bash
sudo useradd --system --no-create-home --shell /bin/false nexus
sudo chown -R nexus:nexus /opt/nexus
```

If a separate Nexus data directory is used, assign the required ownership to that directory as well. Follow the directory paths used in your installation.

**Screenshot:** Add the Nexus service user and ownership screenshot here.

### Step 7: Configure Nexus VM options

Open the Nexus VM options file:

```bash
sudo nano /opt/nexus/bin/nexus.vmoptions
```

Review the memory and other JVM options according to the available EC2 resources and the values used in your practical. Save using `Ctrl + O`, press `Enter`, and exit using `Ctrl + X`.

Do not use memory settings larger than the instance can support.

**Screenshot:** Add the edited Nexus VM options screenshot here.

### Step 8: Create the Nexus systemd service file

Create a service file so Nexus can be managed using `systemctl`:

```bash
sudo nano /etc/systemd/system/nexus.service
```

Use the service configuration appropriate to the installed Nexus version and paths. A basic example is shown below; verify it against the official documentation and your practical setup before using it:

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
Restart=on-abort

[Install]
WantedBy=multi-user.target
```

**Screenshot:** Add the Nexus service file screenshot here.

### Step 9: Save the service file

Save the service file using `Ctrl + O`, press `Enter`, and exit using `Ctrl + X`. Confirm that the file exists:

```bash
sudo ls -l /etc/systemd/system/nexus.service
```

**Screenshot:** Add the saved service file screenshot here.

### Step 10: Enable and start Nexus

Reload systemd, enable the service at boot, start it, and check its status:

```bash
sudo systemctl daemon-reload
sudo systemctl enable nexus
sudo systemctl start nexus
sudo systemctl status nexus
```

The service should show `active (running)` when it starts successfully. If it fails, inspect the service logs:

```bash
sudo journalctl -u nexus -n 100 --no-pager
```

**Screenshot:** Add the Nexus service status screenshot here.

### Step 11: Open the Nexus login page

Open a browser and enter the Nexus URL using the EC2 instance's reachable public IP or DNS name and port `8081`:

```text
http://<EC2_PUBLIC_IP>:8081
```

Ensure the EC2 security group allows inbound TCP port `8081` only from trusted source IP addresses.

**Screenshot:** Add the Nexus login page screenshot here.

### Step 12: Log in for the first time

Use the username `admin`. Retrieve the initial password from the server's Nexus data directory. In a standard installation, the file is commonly located at:

```bash
sudo cat /nexus-data/admin.password
```

The exact data directory may differ if it was customized. Keep the initial password private and do not include it in screenshots or this repository.

**Screenshot:** Add the first-time login screenshot with all password fields hidden.

### Step 13: Set a new admin password

Follow the first-time setup wizard and set a new secure password for the Nexus admin account. Store it in an approved password manager.

**Screenshot:** Add the password update confirmation screenshot without showing the password.

### Step 14: Complete the initial setup

Complete the remaining setup wizard options. Choose whether anonymous access should be enabled according to the security requirements of the practical. Then open the **Browse** section.

For a secured environment, avoid enabling anonymous access unless it is genuinely required.

**Screenshots:** Add the setup wizard and Nexus Browse page screenshots here.

### Step 15: Check the Maven repositories

In the Nexus **Browse** section, locate the Maven repositories:

- `maven-releases`
- `maven-snapshots`

Note the repository URLs shown by your Nexus instance. Prepare Maven's `distributionManagement` configuration using the correct URLs and repository IDs.

**Screenshots:** Add the Maven repository list and repository URL screenshots here.

### Step 16: Update the project's `pom.xml`

Open the Maven project's `pom.xml` file and add the Nexus repository details under `distributionManagement`.

Example structure (replace the example host with your Nexus address):

```xml
<distributionManagement>
    <repository>
        <id>nexus-releases</id>
        <name>Nexus Releases</name>
        <url>http://<NEXUS_HOST>:8081/repository/maven-releases/</url>
    </repository>

    <snapshotRepository>
        <id>nexus-snapshots</id>
        <name>Nexus Snapshots</name>
        <url>http://<NEXUS_HOST>:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

The repository IDs in this file must match the corresponding server IDs in Maven `settings.xml`.

**Screenshot:** Add the updated `pom.xml` screenshot here.

### Step 17: Prepare Maven `settings.xml`

Create or update the Maven `settings.xml` file. Add server entries whose IDs match the repository IDs in `pom.xml`.

Example:

```xml
<settings>
    <servers>
        <server>
            <id>nexus-releases</id>
            <username>YOUR_NEXUS_USERNAME</username>
            <password>YOUR_NEXUS_PASSWORD_OR_TOKEN</password>
        </server>
        <server>
            <id>nexus-snapshots</id>
            <username>YOUR_NEXUS_USERNAME</username>
            <password>YOUR_NEXUS_PASSWORD_OR_TOKEN</password>
        </server>
    </servers>
</settings>
```

Use your own Nexus account details. Do not commit real passwords or tokens. For a real project, use an encrypted Maven password or inject credentials securely through the build environment.

**Screenshots:** Add the `settings.xml` configuration screenshots with secret values hidden.

### Step 18: Verify Maven settings

Check that the Maven settings file is saved in the correct location and that the server IDs match the IDs in `pom.xml`.

The usual user-level location is:

```text
~/.m2/settings.xml
```

Do not print or share the secret values while verifying the file.

**Screenshot:** Add the Maven settings verification screenshot here.

### Step 19: Build and deploy using Maven

From the project directory, run:

```bash
mvn clean deploy
```

This command cleans previous build output, executes the Maven build lifecycle, and deploys the generated artifact to the repository configured in `distributionManagement`.

The project version determines whether Maven deploys to the release or snapshot repository. A version ending in `-SNAPSHOT` is treated as a snapshot version.

**Screenshots:** Add the Maven command and deployment output screenshots here. Hide any credentials or sensitive information.

### Step 20: Verify the deployed artifact

After Maven reports a successful deployment:

1. Open the Nexus web interface.
2. Select **Browse**.
3. Open the relevant Maven repository.
4. Locate the project group, artifact, and version.
5. Confirm that the expected artifact files are present.

**Screenshots:** Add the successful Maven build and deployed artifact screenshots here.

---

## 4. Nexus Integration Using Jenkins

### Step 1: Check the Jenkins service

Connect to the Jenkins EC2 instance and check the service status:

```bash
sudo systemctl status jenkins
```

If Jenkins is not running, inspect its logs before proceeding.

**Screenshot:** Add the Jenkins service status screenshot here.

### Step 2: Open Jenkins

Open Jenkins in a browser using the reachable EC2 public IP or DNS name and the Jenkins port configured in your environment. Log in using your Jenkins account.

**Screenshot:** Add the Jenkins home or login screenshot here.

### Step 3: Create a Pipeline job

1. Select **New Item** in Jenkins.
2. Enter a suitable job name.
3. Select **Pipeline**.
4. Click **OK** to open the job configuration.

**Screenshot:** Add the Pipeline job creation screenshot here.

### Step 4: Add Nexus credentials to Jenkins

Navigate to **Manage Jenkins → Credentials** and add the Nexus login details.

1. Open the appropriate credentials store and domain.
2. Click **Add Credentials**.
3. Select **Username with password**.
4. Enter the Nexus username and password or token.
5. Set a credential ID, for example `nexus-credentials-id`.
6. Save the credentials.

Use the same credential ID in the Jenkins pipeline. Never display the password or token in screenshots.

**Screenshots:** Add the Credentials page, credential type, and saved credential screenshots here with secret values hidden.

### Step 5: Configure JDK and Maven tools

Navigate to **Manage Jenkins → Tools**.

1. Check the configured JDK installation.
2. Check the configured Maven installation.
3. Confirm the installation names.
4. Ensure that the tool names referenced in the Jenkinsfile exactly match the configured names.
5. Save the configuration.

The JDK is used for Java compilation and execution, while Maven builds the project and manages its dependencies.

**Screenshots:** Add the JDK and Maven tool configuration screenshots here.

### Step 6: Enter the Pipeline script

In the Pipeline job configuration, select **Pipeline script** and enter a pipeline that checks out the source code, builds the Maven project, and deploys the artifact to Nexus.

Example Declarative Pipeline (replace the Git URL, branch, tool names, and credential ID with the values used in your Jenkins setup):

```groovy
pipeline {
    agent any

    tools {
        jdk 'jdk25'
        maven 'm1'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: '<YOUR_GIT_REPOSITORY_URL>'
            }
        }

        stage('Maven Build and Deploy') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-credentials-id',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        mkdir -p "$HOME/.m2"
                        cat > "$HOME/.m2/settings.xml" <<EOF
<settings>
  <servers>
    <server>
      <id>nexus-releases</id>
      <username>${NEXUS_USER}</username>
      <password>${NEXUS_PASS}</password>
    </server>
    <server>
      <id>nexus-snapshots</id>
      <username>${NEXUS_USER}</username>
      <password>${NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
EOF
                        mvn clean deploy
                    '''
                }
            }
        }
    }
}
```

**Important:** This is an illustrative pipeline. The server IDs must match the `distributionManagement` IDs in your `pom.xml`. For production, use a securely managed Maven settings file or a suitable credentials/configuration mechanism, and avoid leaving secrets in workspace files or build logs. Configure workspace cleanup and file permissions as appropriate.

**Screenshots:** Add your pipeline script screenshots here.

### Step 7: Save the Pipeline configuration

After entering the pipeline script:

1. Click **Apply** if needed.
2. Click **Save**.
3. Reopen the job configuration if necessary to confirm that the script was saved.

**Screenshot:** Add the saved Jenkins Pipeline configuration screenshot here.

### Step 8: Run the Pipeline

1. Open the Jenkins Pipeline job.
2. Select **Build Now**.
3. Open the running build.
4. Review the Console Output for errors.
5. Confirm that Maven completes the deployment stage.

If the build fails, check the Git repository URL, tool names, Nexus URL, repository IDs, credentials, and network connectivity.

**Screenshot:** Add the Jenkins build execution screenshot here.

### Step 9: Check the Stage View

Open the Pipeline **Stage View** and inspect the status of each stage, such as Git Checkout and Maven Build and Deploy.

A green stage indicates success. If a stage fails, open its console or stage logs and correct the reported issue before running the pipeline again.

**Screenshot:** Add the Jenkins Pipeline Stage View screenshot here.

### Step 10: Verify the artifact in Nexus

After the Jenkins pipeline completes successfully:

1. Open Nexus.
2. Browse the target Maven repository.
3. Find the deployed project and version.
4. Confirm that the artifact generated by Jenkins is present.

This verifies that Jenkins successfully built and deployed the artifact to Nexus.

**Screenshot:** Add the artifact deployed by Jenkins screenshot here.

---

## 5. Verification Checklist

- [ ] Nexus archive downloaded and extracted successfully.
- [ ] Nexus service user and file ownership configured.
- [ ] Nexus systemd service is active and running.
- [ ] Nexus web interface opens on port `8081`.
- [ ] Initial admin setup completed securely.
- [ ] `maven-releases` and `maven-snapshots` repositories are available.
- [ ] Maven `distributionManagement` URLs and repository IDs are correct.
- [ ] Maven `settings.xml` server IDs match the IDs in `pom.xml`.
- [ ] `mvn clean deploy` completes successfully.
- [ ] The artifact is visible in the expected Nexus repository.
- [ ] Jenkins Nexus credentials are configured securely.
- [ ] JDK and Maven tool names match the Jenkinsfile.
- [ ] Jenkins pipeline runs the checkout and deployment stages successfully.
- [ ] The artifact deployed by Jenkins is visible in Nexus.

## 6. Result

Nexus Repository Manager was installed and configured on an EC2 instance. Maven was configured to deploy project artifacts to the Nexus release or snapshot repository. Jenkins was then configured with the required tools and Nexus credentials to automate source checkout, project build, and artifact deployment.

**Expected outcome:** The Jenkins pipeline completes successfully, and the generated artifact is available in the configured Nexus repository. Confirm this outcome with your own build and repository screenshots before marking the practical as completed.

## 7. Important Notes

- Ensure that Nexus is running before starting the deployment stage.
- Allow inbound TCP traffic on port `8081` in the EC2 security group, restricted to trusted source IPs where possible.
- The repository ID in Maven `pom.xml` must match the server ID in Maven `settings.xml`.
- Jenkins credentials must contain a valid Nexus username and password or supported token.
- Maven deployment authentication must be configured through Maven `settings.xml` or another supported Maven authentication method. Merely defining Jenkins environment variables does not automatically make Maven use them.
- Do not expose passwords, access tokens, private keys, or other secrets in screenshots, source code, or public repositories.
- Use the exact Nexus download version, repository URLs, EC2 address, Jenkins tool names, and Git repository URL from your practical.

---

## 8. Suggested Repository Structure

```text
your-repository/
├── README.md
└── Day26_files/
    ├── image001.png
    ├── image002.png
    ├── image003.png
    └── ...
```

Add your practical images to the `Day26_files/` folder. Replace each screenshot instruction above with the corresponding Markdown image link. For example:

```markdown
![Connecting to EC2 and moving to the opt directory](Day26_files/image001.png)
```

Use filenames in the same order as the steps. Before pushing to GitHub, review every screenshot and remove or hide passwords, access tokens, private keys, and other sensitive information.
