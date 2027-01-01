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

**Pipeline configuration page**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/54492b3c-e84a-4846-951e-caf5fbfbdf6a" />

### Step 3 – Configure the Jenkinsfile

The following is an example Declarative Pipeline for the `workshop_app` repository.
<img width="1852" height="1007" alt="760846999-66d5c490-032a-420d-a9f3-12e3452f7ade" src="https://github.com/user-attachments/assets/3325a8aa-f120-4c34-9470-5981679dc0b7" />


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
<img width="1900" height="798" alt="image" src="https://github.com/user-attachments/assets/6956f435-8497-4f9f-9378-6ec9f66e301a" />
<img width="1912" height="912" alt="image" src="https://github.com/user-attachments/assets/abfe63f4-20c0-4ca8-8015-b2e04a2fcc5b" />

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

**Jenkinsfile with all pipeline stages**

### Step 5 – Execute the Pipeline

1. Save the Jenkins pipeline configuration.
2. Return to the Jenkins job page.
3. Click **Build Now**.
4. Open the latest build.
5. Select **Console Output**.
6. Observe the execution of each stage.

The Console Output displays commands, execution progress, errors and the final build status.

**First pipeline execution**

**Pipeline stage results**

### Step 6 – Troubleshoot Maven Errors

During the practical, the pipeline displayed an error indicating that Maven was not available.

Example error:

```text
mvn: not found
```
<img width="1911" height="886" alt="image" src="https://github.com/user-attachments/assets/fa2c53be-28d6-47a4-97b7-d259270ea850" />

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
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e7bff4df-8806-45f4-a8bc-4e5771cc33ce" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/c9397419-8c7d-4144-af7d-778af71a646a" />

Verify the installation:

```bash
mvn -version
```

If Maven is managed through Jenkins Global Tool Configuration, verify that the configured Maven tool name matches the name used in the Jenkinsfile.

**Maven error**
<img width="1913" height="877" alt="image" src="https://github.com/user-attachments/assets/a31b2a10-121a-4e6e-97f8-fe3307c0535e" />
<img width="1900" height="877" alt="image" src="https://github.com/user-attachments/assets/fa928312-f85a-4fa5-b482-31b8a372d72f" />

**Maven installation**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/7613ec9f-7f47-4ced-9239-61341f5a7fcc" />

**Maven version verification**
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 11 17 10 PM" src="https://github.com/user-attachments/assets/4dfd21df-1e58-48fb-835c-6b05cb2a9721" />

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

**Java version**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/0b93f9fa-11c8-4af1-8abc-dedadc3e76ec" />

**Java compiler version**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/031a3bd8-6f9d-4d6e-8be5-6b93cdcb6580" />

### Step 8 – Troubleshoot Docker Installation
<img width="1902" height="965" alt="760860944-5edaf6fb-2f75-49e2-82a8-246632397b09" src="https://github.com/user-attachments/assets/bab6b864-a8b2-41b2-bfc8-5852685aa7ec" />
<img width="1907" height="792" alt="760861899-2ffd3e9b-5aa3-4f52-8406-e7ade96c30ec" src="https://github.com/user-attachments/assets/b46d91b1-9cb0-4ad2-8fe4-dc5976292839" />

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

**Docker installation**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/d60f5258-108f-41f2-8ca3-8066cb989fba" />

**Docker service status**

### Step 9 – Resolve Docker Permission Issues
<img width="1782" height="946" alt="760864491-214f8f97-c41c-4f70-a963-dfb92138d816" src="https://github.com/user-attachments/assets/89f8190d-35cd-4648-8c24-11282de12f47" />
<img width="1895" height="787" alt="760865974-5be6861f-65fe-4430-8836-12353c5f212d" src="https://github.com/user-attachments/assets/b54567f2-ff32-4cc3-925f-f60187fcfa4c" />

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

**Jenkins group membership**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/41e00b73-94d8-4cf9-a955-83626e245011" />

**Docker permission troubleshooting**
<img width="1666" height="957" alt="760874616-560e01d8-9a64-4cfa-95de-9d777946ea4e" src="https://github.com/user-attachments/assets/08ac1c42-cc23-459c-975f-2df3a5202bdd" />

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

**Jenkins jobs directory**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/f31df437-a413-4872-88aa-e859f962cd0a" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/86eb466a-94b9-43cd-95aa-803318f32225" />

**Jenkins build directories**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e481c89f-d5ab-4b84-a897-f979eb2d0c33" />
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 11 19 38 PM" src="https://github.com/user-attachments/assets/29766d79-35c4-45ea-89df-a347d54e70c8" />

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

**Successful pipeline execution**
<img width="1912" height="1007" alt="760875969-79183bc9-878a-4db6-902c-528a1f727754" src="https://github.com/user-attachments/assets/e5761769-2d8a-4992-a794-7022b759f00d" />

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
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/d2cf7e33-2660-46c0-a1e8-f84457a5ba93" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/ccb9fd8c-06e2-49d1-b771-66321ad8aa8a" />

**Docker image verification**
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 11 18 51 PM" src="https://github.com/user-attachments/assets/e06ca337-4d7c-4493-ac5d-f6271a19fb63" />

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
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 9 18 25 PM" src="https://github.com/user-attachments/assets/b654f30a-0195-46a7-ba3b-97e3a99b7a71" />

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

**workshop_app GitHub repository**

### Step 2 – Open the Webhooks Section

1. In repository Settings, locate **Webhooks**.
2. Open the Webhooks section.
3. Click **Add webhook**.

This opens the page used to configure a new webhook.

**GitHub Webhooks settings**

**Add Webhook page**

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

**Payload URL configuration**

**Webhook event selection**

**Webhook created successfully**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/7beab715-4469-4b5a-ad44-1a0258c76a38" />

### Step 4 – Configure the Jenkins GitHub Build Trigger
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/c0a45bd2-8c6f-4aaa-91c2-391c4c5396a7" />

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

**Jenkins Build Triggers section**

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
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 9 34 50 PM" src="https://github.com/user-attachments/assets/4b5f6098-e55b-48cf-9540-a7575d2da2f5" />

<img width="1470" height="956" alt="Screenshot 2026-12-24 at 9 36 07 PM" src="https://github.com/user-attachments/assets/beda727a-f48e-497c-8518-4adec1de0545" />

This helps manage the storage used by older Jenkins build records.

Click **Save** after completing the configuration.

**Discard old builds configuration**

### Step 6 – Update the Pipeline for Docker Deployment
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 11 16 26 PM" src="https://github.com/user-attachments/assets/276aebf0-4eb8-42c8-b54e-22e1fc730ccd" />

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
<img width="1006" height="805" alt="Screenshot 2027-01-01 at 2 40 49 PM" src="https://github.com/user-attachments/assets/0fa9c88a-09d8-4452-a5d1-be1e0d2c1e42" />

This example assumes that:

- The Docker image is named `workshop_app:1.0`.
- The application listens on port `8081` inside the container.
- Host port `8083` is available.
- The Jenkins agent has permission to run Docker.

If your application uses different ports, image names or container names, update the command to match your actual configuration.

Do not add a second copy of an existing Docker Deploy stage. Keep only one deployment stage in the Jenkinsfile.

**Docker Deploy stage in Jenkinsfile**

### Step 7 – Save and Execute the Updated Pipeline

1. Save the Jenkins job configuration.
2. Return to the job dashboard.
3. Click **Build Now** to perform an initial manual test.
4. Open the latest build.
5. Review the Console Output.
6. Check whether all configured stages completed successfully.

**Updated pipeline execution**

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

**Docker image verification**
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 9 40 46 PM" src="https://github.com/user-attachments/assets/ad43deb3-788f-4b7d-b267-403927c8ef34" />

**Running Docker container**

### Step 9 – Verify the Application in the Browser

If the Docker deployment stage completed successfully, open the application using the EC2 public IP address and the configured host port.

For the example port mapping above:

```text
http://<EC2-PUBLIC-IP>:8083
```

Make sure the EC2 security group permits access to the application port only as required for the lab.

The application should load in the browser if the container is running and the application is listening on the configured internal port.

**SApplication opened in the browser**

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

**GitHub commit or push**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/e5bcc4f6-458b-4cd3-aa43-2a0f75101a76" />
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 11 19 25 PM" src="https://github.com/user-attachments/assets/bc4a111e-2d6a-49b9-b258-606e69ec68df" />
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 11 19 38 PM" src="https://github.com/user-attachments/assets/5fbb3fbc-ef1f-47f1-a28b-fda22244c60b" />

**Jenkins automatically triggered build**
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 10 13 36 PM" src="https://github.com/user-attachments/assets/67f05611-810c-4ce8-8720-d446225666d9" />

### Step 11 – Verify Webhook Delivery in GitHub
<img width="1470" height="956" alt="Screenshot 2026-12-25 at 7 11 25 PM" src="https://github.com/user-attachments/assets/a8e87413-3e6d-4c55-9cc3-a0224ff1657b" />

To check webhook communication:

1. Return to the GitHub repository.
2. Open **Settings → Webhooks**.
3. Select the configured Jenkins webhook.
4. Open the **Recent Deliveries** section.
5. Review the latest delivery.
6. Check its response status and delivery details.
<img width="1470" height="956" alt="Screenshot 2026-12-24 at 10 13 36 PM" src="https://github.com/user-attachments/assets/116425c9-c3bd-49b5-b2aa-f305037875db" />

A successful delivery indicates that GitHub was able to send the webhook request and receive a response from the endpoint. Also verify that Jenkins actually started the expected job.

**GitHub webhook delivery status**
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/a1a40933-3853-4b90-8429-05c49457a260" />
<img width="1470" height="956" alt="Screenshot 2026-12-25 at 6 57 29 PM" src="https://github.com/user-attachments/assets/1c0d9484-3564-488f-b8fa-f16305a34af6" />
<img width="1470" height="956" alt="Screenshot 2026-12-25 at 6 59 00 PM" src="https://github.com/user-attachments/assets/c2f8c6a1-1501-4fee-9237-75124c392f91" />
<img width="1470" height="956" alt="Screenshot 2026-12-25 at 6 59 17 PM" src="https://github.com/user-attachments/assets/5be2730b-7549-44fc-baec-5c34c77e9881" />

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

