# Day 18 · Jenkins Fundamentals & Architecture

**Track:** DevOps / CI-CD  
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
