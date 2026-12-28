# Day 18 - Jenkins Fundamentals & Architecture


**Name:** G.Radhika  
**Student Id:** STU-00059  

---

## 1. Introduction to Jenkins

Jenkins is an open-source automation server written in Java. It is widely used in DevOps to automate software building, testing, and deployment.

### Key Features

- Automates repetitive software development tasks.
- Supports Continuous Integration and Continuous Delivery.
- Integrates with tools such as GitHub, Maven, SonarQube, and Docker.
- Provides a large plugin ecosystem.
- Helps identify errors early in the development process.
- Supports distributed builds using agents.


---

## 2. The CI/CD Tool Landscape

Jenkins is one of the popular automation tools used in DevOps. Other CI/CD platforms are also available.

| Tool | Description |
|---|---|
| Jenkins | Open-source automation server with extensive plugins. |
| GitHub Actions | Automates workflows directly within GitHub. |
| GitLab CI/CD | Provides integrated DevOps pipeline management. |
| Travis CI | Hosted CI service for automating builds and tests. |
| AWS CodePipeline | AWS service for automating software release workflows. |
| Azure DevOps | Provides enterprise-level development and pipeline tools. |



---

## 3. Why Do We Need Automation?

Automation is important because manually performing software development tasks becomes difficult when projects grow.

### Wooden Toy Manufacturing Analogy

Software development can be compared to manufacturing a wooden toy:

| Manufacturing Process | Software Development |
|---|---|
| Raw wood | Source code (Git/GitHub) |
| Cutting and shaping | Build and compilation (Maven/Gradle) |
| Checking strength and quality | Automated testing |
| Delivering to stores | Deployment to production |

### Benefits of Automation

- Reduces repetitive manual work.
- Saves development time.
- Improves consistency.
- Identifies errors quickly.
- Supports large-scale projects.
- Improves software quality.



### Manual Work vs Automation

Manual processes may work for small projects, but become difficult when the number of builds and tests increases.

Jenkins helps automate these processes and makes software delivery faster and more reliable.


---

## 4. Continuous Integration (CI)

Continuous Integration is a software development practice in which developers frequently integrate their code changes into a shared repository.

Whenever new code is pushed, an automated pipeline can build and test the application.

### CI Workflow

1. Developer writes the source code.
2. Developer commits and pushes changes.
3. GitHub receives the updated code.
4. Jenkins detects the changes.
5. Maven or Gradle builds the application.
6. JUnit executes automated tests.
7. SonarQube performs code quality analysis.
8. Docker can package the application into a container image.

### Benefits of CI

- Detects bugs early.
- Reduces integration problems.
- Provides faster feedback.
- Improves code quality.
- Makes development more consistent.


---

## 5. Shift Left – Manual Detection vs Automated Feedback

Shift Left means identifying and fixing software problems as early as possible in the development lifecycle.

### Manual Detection

- Developers may identify errors much later.
- Fixing problems can take more time.
- Integration issues may become difficult to resolve.

### Automated Feedback

- Jenkins can trigger builds after code changes.
- Automated tests identify failures quickly.
- SonarQube checks code quality.
- Developers receive faster feedback.

This approach helps identify problems before the application reaches production.


---

## 6. Continuous Delivery and Continuous Deployment

CD has two important approaches: Continuous Delivery and Continuous Deployment.

### Continuous Delivery

- Code is automatically built and tested.
- The application is prepared for release.
- A manual approval may be required before production deployment.

### Continuous Deployment

- Code is automatically built and tested.
- Successful changes are automatically deployed to production.
- No manual approval is required for each release.

### Deployment Environments

Software generally moves through three environments:

1. **Testing Environment:** Used to identify bugs and verify application functionality.
2. **Staging Environment:** A pre-production environment used for final verification.
3. **Production Environment:** The live environment used by actual users.

| Continuous Delivery | Continuous Deployment |
|---|---|
| Manual approval before production release. | Automatic production release. |
| Deployment is ready after successful testing. | Deployment happens after successful checks. |
| Human approval is involved. | No per-release manual approval is required. |


---

## 7. Jenkins Train Analogy – Pipeline Architecture

The Jenkins workflow can be understood using a train example.

| Train Concept | Jenkins Concept |
|---|---|
| Train Engine | Jenkins Server |
| Train Station | GitHub |
| Passengers | Source Code |
| Ticket | Jenkinsfile |
| Train Compartments | Pipeline Stages |

### Explanation

- **Jenkins Server:** Controls and manages the automation pipeline.
- **GitHub:** Stores source code and receives developer changes.
- **Source Code:** The application code submitted by developers.
- **Jenkinsfile:** Defines pipeline stages and steps.
- **Pipeline Stages:** Perform tasks such as building, testing, scanning, and deployment.

Whenever a new commit is pushed to GitHub, Jenkins can receive a notification and start the pipeline.


---

## 8. Webhooks – Automated Pipeline Triggering

A webhook is a mechanism that automatically sends a notification from one application to another whenever a particular event occurs.

### How Webhooks Work with Jenkins

1. A developer makes changes to the source code.
2. The developer pushes the changes to GitHub.
3. GitHub sends an HTTP POST notification to Jenkins.
4. Jenkins receives the notification.
5. Jenkins triggers the configured pipeline.
6. The pipeline performs build and testing operations.

### Benefits of Webhooks

- Automatically triggers Jenkins jobs.
- Reduces manual intervention.
- Provides faster feedback.
- Keeps the development workflow updated.


---

## 9. Jenkins Distributed Architecture – Controller and Agents

Jenkins supports distributed builds using a controller-agent architecture.

When multiple pipeline jobs run simultaneously, a single server may consume significant CPU, RAM, and disk resources.

### Jenkins Controller

The controller is responsible for:

- Managing Jenkins jobs.
- Scheduling pipeline tasks.
- Receiving webhook notifications.
- Monitoring build execution.
- Assigning work to available agents.

### Jenkins Agents

Agents are worker machines that execute assigned pipeline tasks.

For example:

- Agent 1: Maven builds.
- Agent 2: SonarQube code analysis.
- Agent 3: JUnit testing.
- Agent 4: Docker packaging.

### Advantages

- Distributes workload.
- Supports parallel execution.
- Improves resource utilization.
- Helps manage multiple pipeline jobs.

**Note:** The older terms Master and Slave are commonly replaced with Controller and Agent in modern Jenkins documentation.


---

## 10. Jenkins Plugins and Stage View

Plugins are additional software components that extend Jenkins functionality and allow integration with external tools.

### Common Integrations

| Tool | Purpose |
|---|---|
| Git/GitHub | Source code management |
| Maven/Gradle | Application building |
| SonarQube | Code quality and security analysis |
| JUnit | Automated testing |
| Docker | Containerization |
| Pipeline Stage View | Visual representation of pipeline stages |

### Pipeline Stage View

Pipeline Stage View provides a graphical representation of pipeline execution.

It helps developers understand:

- Which stages are successful.
- Which stages are running.
- Which stages have failed.
- How much time each stage takes.



## 11. Learning Outcomes

After completing Day 18, I understood:

- The fundamentals and importance of Jenkins.
- Why automation is required in software development.
- The differences between Continuous Integration, Continuous Delivery, and Continuous Deployment.
- The role of Jenkins in CI/CD pipelines.
- The importance of GitHub webhooks in automatic pipeline triggering.
- The Jenkins controller-agent architecture.
- How Jenkins plugins integrate external development tools.
- How Pipeline Stage View helps monitor pipeline execution.
- How automation improves development speed, consistency, and software quality.

---

**Focus:** Jenkins automation, architecture, jobs, plugins and CI/CD.

## Overview
This session introduces **Jenkins**, an open-source automation server used to automate software workflows such as building, testing and delivering applications. The trainer explained the core concepts and how Jenkins components work together.

## By the end of this day you can
- Understand Jenkins architecture.
- Explain Jenkins jobs and plugins.
- Understand Jenkins in CI/CD.

## Topics covered
Jenkins · Controller · Agent · Jobs · Plugins · CI/CD

---

## 1. What is Jenkins?
Jenkins is an automation server that helps teams automate repeatable software tasks. Jobs can run manually or in response to configured triggers such as source-code changes.

**Why Jenkins is used**
- Automates build and test tasks.
- Provides feedback about build results.
- Integrates with source-control and development tools.
- Supports pipeline-based workflows.
- Can distribute work across agents.

## 2. Jenkins architecture: Controller and Agent

![Jenkins architecture](images/01_jenkins_architecture.png)

**Controller:** The central Jenkins service. It provides the web interface, stores job configuration, schedules work and coordinates agents.

**Agent:** A machine or execution environment that performs work assigned by the controller. Agents can provide different operating systems, tools or resources.

**How they work together**
1. A user or automation trigger starts a job.
2. The controller places work in its queue.
3. The controller selects an appropriate available agent.
4. The agent executes the build steps.
5. Jenkins makes the result and logs available.

For a small learning setup, the controller may also run builds. Larger environments commonly use separate agents.

## 3. Jenkins in CI/CD

![CI CD pipeline](images/02_ci_cd_pipeline.png)

**Continuous Integration (CI):** Developers frequently merge code into a shared repository. Automated builds and tests help detect problems early.

**Continuous Delivery / Deployment (CD):** After validation, software moves through delivery stages. Continuous delivery generally keeps a release ready for approval; continuous deployment automatically releases qualifying changes.

**Typical workflow**
1. Developer pushes code to a Git repository.
2. A webhook or configured trigger starts Jenkins, or a user starts a build manually.
3. Jenkins checks out the source code.
4. The job builds the application.
5. Automated tests run.
6. If checks pass, the pipeline can package or deploy the application.

## 4. Jenkins Jobs and Builds

![Jenkins jobs and builds](images/03_jobs_builds.png)

A **job** is a configured task Jenkins can execute. A **build** is one execution of that job.

**Common job types**
- **Freestyle project:** A straightforward job configured through the web interface.
- **Pipeline:** A workflow defined as code, often in a `Jenkinsfile`.
- **Multibranch Pipeline:** Discovers branches containing a `Jenkinsfile` and runs their pipelines.

A build page can show its number, status, console output, changes, test reports and artifacts (depending on configuration).

## 5. Jenkins Plugins

![Jenkins plugins](images/04_plugins.png)

Plugins extend Jenkins with integrations and capabilities.

Examples:
- **Git plugin:** Integrates jobs with Git repositories.
- **Pipeline plugin:** Provides pipeline workflow functionality.
- **Credentials-related plugins:** Help jobs use stored credentials securely.
- Other plugins support notifications, test reports, artifact storage and cloud integrations.

**Good practice:** Install only required plugins, choose trusted and maintained plugins, and keep Jenkins and plugins updated.

## 6. Practical: Create and run a basic Jenkins job

![Basic job workflow](images/05_basic_job.png)

This beginner-friendly exercise demonstrates a Freestyle project. Menu names may vary slightly by Jenkins version and installed plugins.

1. Open your authorized Jenkins training instance in a browser and sign in.
2. From the dashboard, select **New Item**.
3. Enter a name such as `day18-first-job`.
4. Select **Freestyle project**, then choose **OK**.
5. Find the **Build Steps** section.
6. Select **Add build step** and choose the command option for your agent:
   - Linux/macOS: **Execute shell**
   - Windows: **Execute Windows batch command**
7. For a simple Linux/macOS test, enter:

   ```bash
   echo "Hello from my first Jenkins job"
   ```

8. Select **Save**.
9. On the job page, select **Build Now**.
10. Open the new build in **Build History**, then select **Console Output**.
11. Confirm that the message appears and the build finishes successfully.

**What this practical demonstrates:** creating a job, configuring a build step, triggering a build and reading its output. This is a basic exercise, not a complete application CI/CD pipeline.

## 7. Key terms

| Term | Meaning |
|---|---|
| Jenkins | Automation server for software workflows |
| Controller | Coordinates Jenkins and schedules work |
| Agent | Executes assigned build steps |
| Job | Configured task |
| Build | One execution of a job |
| Plugin | Extension that adds functionality |
| Pipeline | Automated sequence of stages or steps |
| CI | Continuous Integration |
| CD | Continuous Delivery or Continuous Deployment |

## 8. Key takeaways
- Jenkins automates software development workflows.
- The controller coordinates jobs; agents execute assigned work.
- Jobs define tasks; builds are individual executions.
- Plugins extend Jenkins and integrate it with other tools.
- Jenkins can automate checkout, build, test and deployment stages.

## 9. Useful documentation
- [Jenkins User Documentation](https://www.jenkins.io/doc/)
- [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/)
- [Using Jenkins agents](https://www.jenkins.io/doc/book/using/using-agents/)
- [Managing plugins](https://www.jenkins.io/doc/book/managing/plugins/)
- [Getting started](https://www.jenkins.io/doc/pipeline/tour/getting-started/)

---

**Day 18 completed — Jenkins Fundamentals & Architecture.**
