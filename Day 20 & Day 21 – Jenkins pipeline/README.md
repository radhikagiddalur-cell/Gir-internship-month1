# Day 20 & Day 21 – Jenkins Pipeline and Jenkins Webhooks

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topics:** Jenkins Pipeline and Jenkins Webhooks

---

# 1. Introduction

In this session, we learned how Jenkins pipelines and GitHub webhooks help automate the software development process.

Day 20 focused on Jenkins pipelines, Jenkinsfile, Groovy syntax, pipeline stages, steps and build logs.

Day 21 focused on GitHub webhooks and Jenkins integration. We learned how GitHub can automatically notify Jenkins when changes are pushed to a repository and trigger a new pipeline build.

These concepts are important in Continuous Integration and Continuous Delivery (CI/CD), because they reduce manual work and help automate application building and deployment.

---

# Part A – Day 20: Jenkins Pipeline

## 2. What is a Jenkins Pipeline?

A Jenkins Pipeline is a collection of automated steps used to build, test and deploy an application.

Instead of executing every task manually, we can define the complete workflow in a pipeline. Jenkins then executes the defined stages in sequence.

A pipeline helps developers automate repetitive tasks and monitor the complete application build process.

## 3. What is a Jenkinsfile?

A Jenkinsfile is a text file that contains the instructions for executing a Jenkins pipeline.

It defines:
- Pipeline configuration.
- Agent information.
- Stages.
- Steps.
- Commands to execute.
- Build and deployment activities.

A Jenkinsfile is generally stored in the application's Git repository so that pipeline configuration can be maintained along with the source code.

## 4. What is Groovy?

Groovy is a programming language used to write Jenkins pipeline scripts.

Jenkins uses Groovy-based syntax to define pipeline instructions and automate different activities.

It helps organize pipeline stages and commands in a structured format.

## 5. Pipeline Stages

A stage represents a major activity in the pipeline.

Common Jenkins pipeline stages include:

1. **Git Checkout:** Retrieves the source code from GitHub.
2. **Test:** Executes application test cases.
3. **Build:** Compiles and packages the application.
4. **Docker Build:** Creates a Docker image.
5. **Docker Deploy:** Runs the application using the created Docker image, when deployment is part of the pipeline.

Stages make it easier to monitor pipeline execution and identify where an error occurs.

## 6. Pipeline Steps

Steps are individual instructions executed inside a pipeline stage.

Examples:

```groovy
git branch: 'main', url: 'https://github.com/radhikagiddalur-cell/workshop_app.git'

sh 'mvn clean test'

sh 'mvn clean package -DskipTests'

sh 'docker build -t workshop_app:1.0 .'
```

Jenkins executes these commands according to the order defined in the Jenkinsfile.

## 7. Types of Jenkins Pipelines

### 7.1 Declarative Pipeline

A Declarative Pipeline uses a structured syntax with predefined sections such as:

- `pipeline`
- `agent`
- `stages`
- `stage`
- `steps`

It is easy to read and maintain, especially for beginners.

### 7.2 Scripted Pipeline

A Scripted Pipeline uses Groovy-based programming syntax and provides more flexibility for complex pipeline logic.

## 8. Practical Implementation – Creating and Executing a Jenkins Pipeline

In this practical, we worked with Jenkins running on an AWS EC2 instance. We configured the Internship Pipeline job and used a Jenkinsfile to automate the application workflow.

### Step 1 – Connect to the Jenkins EC2 Instance

1. Log in to the AWS Management Console.
2. Open the EC2 service.
3. Select the Jenkins EC2 instance.
4. Check that the instance is running.
5. Connect to the instance using SSH.

Example Mac Terminal command:

```bash
cd ~/Downloads
chmod 400 Aws.pem
ssh -i "Aws.pem" ubuntu@<EC2-PUBLIC-IP-OR-DNS>
```

Replace the placeholder with your own EC2 public IP address or DNS.

Open Jenkins in the browser:

```text
http://<JENKINS-PUBLIC-IP>:8080
```

**Jenkins EC2 instance and connection**
<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 30 17 PM" src="https://github.com/user-attachments/assets/59dea3e3-cfbf-4a95-ae2e-867def316d9e" />
<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 35 23 PM" src="https://github.com/user-attachments/assets/85c262d8-bf1a-4603-9f41-ed6a1ab7837f" />



### Step 2 – Open the Internship Pipeline Job

1. Open the Jenkins dashboard.
2. Select the `Internship-pipeline` job.
3. Click **Configure**.
4. Navigate to the Pipeline configuration section.
5. Review the existing pipeline script.
6. Update the script according to the required stages.
7. Save the configuration.

The pipeline used in our practical included the following stages:

1. Git Checkout
2. Test
3. Build
4. Docker Image

**Internship Pipeline job**
<img width="1470" height="956" alt="Screenshot 2026-12-23 at 9 07 00 PM" src="https://github.com/user-attachments/assets/1a8e8d6a-e7b3-411b-b1ec-b5419954ed75" />

**Screenshot 4 – Pipeline configuration page**

### Step 3 – Configure the Jenkinsfile

The following is an example Declarative Pipeline for the `workshop_app` repository.

```groovy
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/radhikagiddalur-cell/workshop_app.git'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn clean test'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Image') {
            steps {
                sh 'docker build -t workshop_app:1.0 .'
            }
        }

    }
}
```

**Note:** This example assumes the Jenkins agent running the pipeline has Java, Maven and Docker available and has permission to use Docker. If your Jenkins job uses a specific agent label, configure the `agent` section to match that agent.

### Step 4 – Understand the Jenkinsfile

**A. Pipeline and Agent**

```groovy
pipeline {
    agent any
}
```

- `pipeline` defines the complete pipeline.
- `agent any` allows Jenkins to run the pipeline on any available agent that meets the requirements.

**B. Git Checkout Stage**

```groovy
git branch: 'main',
    url: 'https://github.com/radhikagiddalur-cell/workshop_app.git'
```

This retrieves the source code from the `main` branch of the GitHub repository.

**C. Test Stage**

```groovy
sh 'mvn clean test'
```

This command cleans previous build files and executes the available Maven test cases.

**D. Build Stage**

```groovy
sh 'mvn clean package -DskipTests'
```

This command packages the Java application into a JAR file.

The `-DskipTests` option skips running tests again because the Test stage already executes them.

**E. Docker Image Stage**

```groovy
sh 'docker build -t workshop_app:1.0 .'
```

This command creates a Docker image using the Dockerfile in the current project directory.

- `workshop_app` is the image name.
- `1.0` is the image tag.
- `.` represents the current directory and Docker build context.

**Screenshot 5 – Jenkinsfile with all pipeline stages**

### Step 5 – Execute the Pipeline

1. Save the Jenkins pipeline configuration.
2. Return to the Jenkins job page.
3. Click **Build Now**.
4. Open the latest build.
5. Select **Console Output**.
6. Observe the execution of each stage.

The Console Output displays commands, execution progress, errors and the final build status.

**Screenshot 6 – First pipeline execution**

**Screenshot 7 – Pipeline stage results**

### Step 6 – Troubleshoot Maven Errors

During the practical, the pipeline displayed an error indicating that Maven was not available.

Example error:

```text
mvn: not found
```

This means Maven is not installed or is not available in the environment used by the Jenkins agent.

To check Maven on an Ubuntu instance:

```bash
mvn -version
```

If Maven is not installed, install it on the machine where the pipeline executes:

```bash
sudo apt update
sudo apt install maven -y
```

Verify the installation:

```bash
mvn -version
```

If Maven is managed through Jenkins Global Tool Configuration, verify that the configured Maven tool name matches the name used in the Jenkinsfile.

**Screenshot 8 – Maven error in Console Output**

**Screenshot 9 – Maven installation**

**Screenshot 10 – Maven version verification**

### Step 7 – Check Java Configuration

Jenkins and the Java application require a suitable Java environment.

Check the Java version:

```bash
java -version
```

Check the Java compiler:

```bash
javac --version
```

If the required JDK is missing, install a supported JDK version according to the Jenkins and application requirements.

Example:

```bash
sudo apt update
sudo apt install openjdk-25-jdk-headless -y
```

Verify the compiler:

```bash
javac --version
```

Also check the Java installation configured under:

**Jenkins Dashboard → Manage Jenkins → Tools**

Make sure the configured JDK name matches the pipeline configuration.

**Screenshot 11 – Java version**

**Screenshot 12 – Java compiler version**

### Step 8 – Troubleshoot Docker Installation

After resolving the Maven and Java issues, the pipeline may reach the Docker Image stage and display a Docker-related error.

Check whether Docker is installed:

```bash
docker --version
```

If Docker is not installed on an Ubuntu agent:

```bash
sudo apt update
sudo apt install docker.io -y
```

Check Docker service status:

```bash
sudo systemctl status docker
```

Start Docker if required:

```bash
sudo systemctl start docker
```

Enable Docker at system startup:

```bash
sudo systemctl enable docker
```

**Screenshot 13 – Docker installation**

**Screenshot 14 – Docker service status**

### Step 9 – Resolve Docker Permission Issues

During the practical, Docker access can fail with a permission-denied error when the Jenkins user cannot access the Docker socket.

Check the Jenkins user's group membership:

```bash
groups jenkins
```

Add Jenkins to the Docker group:

```bash
sudo usermod -aG docker jenkins
```

Restart Jenkins so the service can load the updated group membership:

```bash
sudo systemctl restart jenkins
```

Check the Docker service:

```bash
sudo systemctl status docker
```

Check the group membership again:

```bash
groups jenkins
```

**Important:** Membership in the Docker group grants powerful access to the host. Use this only on an appropriately secured lab or server and follow your organization's security policy.

**Screenshot 15 – Jenkins group membership**

**Screenshot 16 – Docker permission troubleshooting**

### Step 10 – Explore Jenkins Build Directories

Jenkins stores job information and build records in its home directory.

On a standard Ubuntu installation, the Jenkins home directory is commonly:

```bash
/var/lib/jenkins
```

Explore the directories:

```bash
cd /var/lib/jenkins
ls -la
```

Open the jobs directory:

```bash
cd jobs
ls
```

Open the Internship Pipeline job directory:

```bash
cd Internship-pipeline
ls
```

Explore the build records:

```bash
cd builds
ls
```

Each build number represents an individual execution of the job.

For example, build directories may be named:

```text
1
2
3
4
```

Open a build directory to inspect its files:

```bash
cd 4
ls -la
```

The exact build number depends on your Jenkins job.

**Screenshot 17 – Jenkins jobs directory**

**Screenshot 18 – Jenkins build directories**

### Step 11 – Execute the Pipeline Again

After resolving the required Java, Maven and Docker configuration issues:

1. Return to the Jenkins dashboard.
2. Open the `Internship-pipeline` job.
3. Click **Build Now**.
4. Open the latest build.
5. Check the Stage View and Console Output.

The expected stages are:

- Git Checkout
- Test
- Build
- Docker Image

Record the actual result of each stage. If a stage fails, check its Console Output before proceeding.

**Screenshot 19 – Successful pipeline execution**

### Step 12 – Verify the Docker Image

After the Docker Image stage completes successfully, verify that the image was created.

```bash
sudo docker images
```

Check whether the expected image and tag are displayed:

```text
workshop_app    1.0
```

The output should match the image name and tag configured in your Jenkinsfile.

**Screenshot 20 – Docker image verification**

### Step 13 – Check the Jenkins Workspace

Jenkins uses a workspace to store the source code and files used during a job execution.

Navigate to the workspace:

```bash
cd /var/lib/jenkins/workspace
ls
```

Open the Internship Pipeline workspace:

```bash
cd Internship-pipeline
ls -la
```

The workspace contains the project files retrieved from GitHub and files generated during the build.

**Screenshot 21 – Jenkins workspace**

---

# Part B – Day 21: Jenkins Webhooks

## 9. What is a Webhook?

A webhook is a mechanism through which one application automatically sends a notification to another application when a particular event occurs.

Instead of continuously checking for changes, the receiving application gets notified when an event takes place.

In our practical, GitHub sends notifications to Jenkins when changes are pushed to the connected repository.

## 10. What are GitHub Webhooks?

GitHub webhooks allow a repository to send event notifications to an external application through HTTP requests.

When GitHub is connected to Jenkins, a webhook can notify Jenkins about repository events such as:

- Code pushes.
- Pull request activities.
- Other configured repository events.

Jenkins can then trigger the configured job automatically.

## 11. What are Build Triggers?

Build triggers define when Jenkins should start a job.

Common build triggers include:

- Manual build trigger.
- Scheduled build trigger.
- GitHub webhook trigger.
- Source Code Management polling.

The GitHub webhook trigger helps Jenkins start a build when a configured repository event occurs.

## 12. How GitHub Webhooks Work with Jenkins

The basic workflow is:

1. A developer modifies the application source code.
2. The developer commits the changes.
3. The changes are pushed to GitHub.
4. GitHub sends a webhook notification to Jenkins.
5. Jenkins receives the notification.
6. The configured job starts automatically.
7. Jenkins executes the pipeline stages.
8. The build result is displayed in Jenkins.

## 13. Practical Implementation – Configuring GitHub Webhooks with Jenkins

In this practical, we connected the `workshop_app` GitHub repository with Jenkins using a webhook.

The purpose was to trigger the Jenkins pipeline automatically whenever a change was pushed to GitHub.

### Step 1 – Open the GitHub Repository

1. Open GitHub in the browser.
2. Log in to your GitHub account.
3. Open the `workshop_app` repository.
4. Click **Settings**.

Repository:

```text
https://github.com/radhikagiddalur-cell/workshop_app
```

**Screenshot 22 – workshop_app GitHub repository**

### Step 2 – Open the Webhooks Section

1. In repository Settings, locate **Webhooks**.
2. Open the Webhooks section.
3. Click **Add webhook**.

This opens the page used to configure a new webhook.

**Screenshot 23 – GitHub Webhooks settings**

**Screenshot 24 – Add Webhook page**

### Step 3 – Configure the GitHub Webhook

In the Add Webhook page, enter the Jenkins webhook endpoint in the Payload URL field.

For the Jenkins GitHub integration, the endpoint is generally:

```text
https://<JENKINS-DOMAIN>/github-webhook/
```

If your lab uses a public IP and HTTP, the corresponding format is:

```text
http://<JENKINS-PUBLIC-IP>:8080/github-webhook/
```

Use the actual Jenkins address configured for your environment.

Select the following settings:

- **Content type:** `application/json`
- **Which events would you like to trigger this webhook?** Select the events required for the practical. For a push-triggered pipeline, choose **Just the push event**.

Click **Add webhook**.

**Security note:** Prefer HTTPS for webhook communication. Do not expose Jenkins unnecessarily to the public internet. Restrict network access and protect the Jenkins server. If webhook secrets are configured in your integration, keep them private and never add them to screenshots or GitHub.

**Screenshot 25 – Payload URL configuration**

**Screenshot 26 – Webhook event selection**

**Screenshot 27 – Webhook created successfully**

### Step 4 – Configure the Jenkins GitHub Build Trigger

After creating the webhook in GitHub, return to Jenkins.

1. Open the Jenkins dashboard.
2. Select the `Internship-pipeline` job.
3. Click **Configure**.
4. Navigate to the **Build Triggers** section.
5. Select:

```text
GitHub hook trigger for GITScm polling
```

6. Review the remaining job configuration.
7. Click **Save**.

This setting allows Jenkins to react to GitHub webhook notifications and check for repository changes.

**Screenshot 28 – Jenkins Build Triggers section**

### Step 5 – Configure Build Retention

In the Jenkins job configuration, open the General section.

If required by the practical, select:

```text
Discard old builds
```

Set the maximum number of builds to keep according to the trainer's instructions.

For example:

```text
Max # of builds to keep: 2
```

This helps manage the storage used by older Jenkins build records.

Click **Save** after completing the configuration.

**Screenshot 29 – Discard old builds configuration**

### Step 6 – Update the Pipeline for Docker Deployment

If the practical requires an additional Docker deployment stage, update the Jenkinsfile after confirming that the build agent has Docker access.

The following is an example deployment stage for a lab application:

```groovy
stage('Docker Deploy') {
    steps {
        sh '''
            docker rm -f workshop_app || true
            docker run -d \
                --restart unless-stopped \
                --name workshop_app \
                -p 8083:8081 \
                workshop_app:1.0
        '''
    }
}
```

This example assumes that:

- The Docker image is named `workshop_app:1.0`.
- The application listens on port `8081` inside the container.
- Host port `8083` is available.
- The Jenkins agent has permission to run Docker.

If your application uses different ports, image names or container names, update the command to match your actual configuration.

Do not add a second copy of an existing Docker Deploy stage. Keep only one deployment stage in the Jenkinsfile.

**Screenshot 30 – Docker Deploy stage in Jenkinsfile**

### Step 7 – Save and Execute the Updated Pipeline

1. Save the Jenkins job configuration.
2. Return to the job dashboard.
3. Click **Build Now** to perform an initial manual test.
4. Open the latest build.
5. Review the Console Output.
6. Check whether all configured stages completed successfully.

**Screenshot 31 – Updated pipeline execution**

### Step 8 – Verify Docker Image and Container

Check the created Docker image:

```bash
sudo docker images
```

Check the running containers:

```bash
sudo docker ps
```

If the container is not running, inspect its logs:

```bash
sudo docker logs workshop_app
```

Check that the container's port mapping matches the Jenkins deployment configuration.

**Screenshot 32 – Docker image verification**

**Screenshot 33 – Running Docker container**

### Step 9 – Verify the Application in the Browser

If the Docker deployment stage completed successfully, open the application using the EC2 public IP address and the configured host port.

For the example port mapping above:

```text
http://<EC2-PUBLIC-IP>:8083
```

Make sure the EC2 security group permits access to the application port only as required for the lab.

The application should load in the browser if the container is running and the application is listening on the configured internal port.

**Screenshot 34 – Application opened in the browser**

### Step 10 – Test Automatic Build Triggering Through GitHub

Now test whether the webhook automatically triggers the Jenkins pipeline.

1. Open the `workshop_app` repository on GitHub.
2. Make a small, safe change to a project file.
3. Commit the change.
4. Push the change to the `main` branch.
5. Open the Jenkins dashboard.
6. Select the `Internship-pipeline` job.
7. Check the build history.

If the webhook is configured correctly, Jenkins should automatically start a new build after receiving the GitHub push notification.

Open the latest build and check its Console Output and stage results.

**Screenshot 35 – GitHub commit or push**

**Screenshot 36 – Jenkins automatically triggered build**

### Step 11 – Verify Webhook Delivery in GitHub

To check webhook communication:

1. Return to the GitHub repository.
2. Open **Settings → Webhooks**.
3. Select the configured Jenkins webhook.
4. Open the **Recent Deliveries** section.
5. Review the latest delivery.
6. Check its response status and delivery details.

A successful delivery indicates that GitHub was able to send the webhook request and receive a response from the endpoint. Also verify that Jenkins actually started the expected job.

**Screenshot 37 – GitHub webhook delivery status**

---

# 14. Troubleshooting

| Problem | Possible reason | Solution |
|---|---|---|
| `mvn: not found` | Maven is unavailable on the build agent | Install Maven or configure the correct Jenkins Maven tool |
| Java command not found | Java is missing or PATH is incorrect | Install a compatible JDK and check Jenkins tool configuration |
| `docker: command not found` | Docker is not installed on the agent | Install Docker on the machine executing the pipeline |
| Docker permission denied | Jenkins user cannot access Docker | Review Docker group membership and restart Jenkins |
| Docker image build fails | Dockerfile or build context problem | Check the Dockerfile and Console Output |
| Docker container name already exists | An older container uses the same name | Inspect containers and handle the existing container before deployment |
| Application port already allocated | Another service is using the host port | Check port usage and choose an available port |
| Webhook does not trigger Jenkins | Incorrect URL or trigger configuration | Check the GitHub Payload URL and Jenkins build trigger |
| Webhook delivery fails | Jenkins endpoint is unreachable | Check Jenkins availability, network rules and webhook delivery details |
| Webhook succeeds but no build starts | Job trigger or repository configuration issue | Check the job configuration, branch and SCM settings |

---

# 15. Important Jenkins Commands

```bash
# Check Java version
java -version

# Check Java compiler
javac --version

# Check Maven version
mvn -version

# Check Docker version
docker --version

# Check Docker service
sudo systemctl status docker

# Restart Jenkins
sudo systemctl restart jenkins

# Check Jenkins service
sudo systemctl status jenkins

# List Docker images
sudo docker images

# List running Docker containers
sudo docker ps

# Check Docker container logs
sudo docker logs workshop_app
```

---

# 16. Benefits of Jenkins Pipelines and Webhooks

- Automates build and testing activities.
- Reduces manual execution of repetitive tasks.
- Helps identify errors through build logs.
- Connects GitHub with Jenkins.
- Automatically triggers builds after configured repository events.
- Improves the Continuous Integration workflow.
- Makes application build and deployment activities more consistent.

---

# 17. Conclusion

In this combined Day 20 and Day 21 practical, we learned how Jenkins pipelines automate the application build process and how GitHub webhooks connect source-code changes with Jenkins.

We created and configured a Jenkins pipeline using a Jenkinsfile and explored stages such as Git Checkout, Test, Build and Docker Image.

We also learned how to troubleshoot Maven, Java and Docker configuration issues, inspect Jenkins build records and verify Docker images and containers.

In the webhook practical, we connected the `workshop_app` GitHub repository with Jenkins, enabled the GitHub build trigger and tested automatic pipeline execution after pushing changes to GitHub.

These activities helped us understand how Jenkins pipelines and GitHub webhooks work together in a CI/CD workflow.

---

# 18. Practical Screenshots

Upload your own practical screenshots in the same folder as this `README.md`, or create a `screenshots` folder and update the image paths accordingly.

Suggested screenshot order:

1. Jenkins EC2 instance and connection
2. Jenkins dashboard
3. Internship Pipeline job
4. Pipeline configuration page
5. Jenkinsfile with pipeline stages
6. First pipeline execution
7. Pipeline stage results
8. Maven error
9. Maven installation
10. Maven version verification
11. Java version
12. Java compiler version
13. Docker installation
14. Docker service status
15. Jenkins group membership
16. Docker permission troubleshooting
17. Jenkins jobs directory
18. Jenkins build directories
19. Successful pipeline execution
20. Docker image verification
21. Jenkins workspace
22. workshop_app GitHub repository
23. GitHub Webhooks settings
24. Add Webhook page
25. Payload URL configuration
26. Webhook event selection
27. Webhook created successfully
28. Jenkins Build Triggers section
29. Discard old builds configuration
30. Docker Deploy stage
31. Updated pipeline execution
32. Docker image verification
33. Running Docker container
34. Application opened in browser
35. GitHub commit or push
36. Jenkins automatically triggered build
37. GitHub webhook delivery status

Example Markdown image syntax:

```markdown
![Jenkins Dashboard](screenshots/02-jenkins-dashboard.png)
```

