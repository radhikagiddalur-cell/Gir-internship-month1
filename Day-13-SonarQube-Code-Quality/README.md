# Day 13 · SonarQube — Code Quality Analysis
**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 14 December 2026  
**Topics:** SonarQube · Code smells · Bugs · Vulnerabilities · Quality profiles · Quality gates    
**Tool:** SonarQube Community  

## Overview :-
This session introduced SonarQube and how automated static code analysis helps improve software quality. The trainer explained the concepts in detail and demonstrated the practical workflow using SonarQube Community, Docker, a project analysis token, and a Java/Maven project.

## Learning outcomes :-
- Understand static code analysis.
- Interpret code quality findings.
- Understand quality profiles and quality gates.
  
## Focus: SonarQube — Code Quality Analysis

## 1. What is SonarQube?
SonarQube is a code quality and security analysis platform. It examines source code and reports issues that may affect maintainability, reliability, and security. It helps developers identify problems early and track code quality over time.

## 2. Static code analysis
Static code analysis checks source code without running the application. The analyzer examines code structure and patterns to identify potential defects, security weaknesses, and maintainability problems.

Benefits:
- Finds issues early in development.
- Encourages consistent coding standards.
- Helps teams prioritize technical debt.
- Provides repeatable checks in development and CI/CD.

## 3. Types of findings
- **Bugs:** coding issues that may cause incorrect behaviour or runtime failures.
- **Vulnerabilities:** weaknesses that could expose an application or its data to security risks.
- **Code smells:** maintainability issues that make code harder to understand, modify, or extend.
- **Security Hotspots:** code that needs manual review to determine whether it creates a security risk.

## 4. Quality profiles
A Quality Profile is a collection of rules used when analyzing a programming language. It determines which rules are active and which issues can be reported. Teams can use an existing profile or customize one to match their coding standards.

## 5. Quality gates
A Quality Gate is a set of conditions used to decide whether analyzed code meets the team's quality requirements. Conditions may include new bugs, vulnerabilities, code smells, test coverage, and duplication. A failed gate means one or more configured conditions were not met; it does not automatically mean the application cannot run.

## 6. Practical workflow :-
**Start the EC2 Instance and Configure the Inbound Rule**

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 1 35 25 PM" src="https://github.com/user-attachments/assets/7c5d558f-4b7f-4155-a0a0-5b0b7a3d480a" />

**Opened the AWS EC2 console.  
Started the EC2 instance.**

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 1 42 17 PM" src="https://github.com/user-attachments/assets/8e8d3ca2-779c-4176-8402-5f9f055ffaaa" />

<img width="1470" height="956" alt="Screenshot 2026-12-20 at 1 42 27 PM" src="https://github.com/user-attachments/assets/0bef451e-3900-4f1e-ae38-54202f0e3f6d" />

**Opened the security group's inbound rules.  
Added a new inbound rule for port 9000.  
Port 9000 is used to access the SonarQube web interface.**


**Access SonarQube on Docker Hub**
<img width="1300" height="355" alt="image" src="https://github.com/user-attachments/assets/9082eb23-24f1-43cf-8bd0-4a34b2b3d4f1" />

**Opened Docker Hub.  
Searched for the SonarQube image.  
Opened the SonarQube repository.  
Viewed the available configuration instructions.**


The class workflow covered starting SonarQube with Docker, opening the web interface, updating the initial password, creating a project, generating a token, configuring analysis properties, running Maven analysis, and reviewing results.

### Start SonarQube with Docker
```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

### Check the container
```bash
docker ps
```

### Open the dashboard
```text
http://YOUR_SERVER_IP:9000
```
For a local installation, use `http://localhost:9000`.

### Maven analysis example
Run from the Java project's directory, replacing the example values with those created for your project:

```bash
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=YOUR_PROJECT_KEY \
  -Dsonar.projectName="YOUR_PROJECT_NAME" \
  -Dsonar.host.url=http://YOUR_SERVER_IP:9000 \
  -Dsonar.token="$SONAR_TOKEN"
```

Keep the token private. Do not place real tokens, passwords, SSH keys, or AWS credentials in screenshots, README files, or Git commits. Prefer a protected environment variable or CI secret.

## 7. Reading analysis results
After analysis completes, review:
- **Issues:** findings raised by active rules.
- **Bugs:** reliability-related findings.
- **Vulnerabilities:** security-related findings.
- **Code smells:** maintainability findings.
- **Security Hotspots:** items requiring manual review.
- **Measures:** metrics such as coverage and duplication, when available.
- **Quality Gate:** whether configured quality conditions passed.

Read the rule description before changing code. After fixing an issue, rerun analysis to verify the result.

## 8. Practical steps:-

### Step 1 — Start the SonarQube Community container using Docker.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/79a5ae0a-b56d-4610-ac2a-1e362d2cb603" />

### Configure SonarQube Using GitHub

**Opened GitHub. 
Copied the SonarQube configuration from Docker Hub.  
Pasted the configuration into the GitHub project.  
Encountered a configuration conflict while setting up SonarQube.**

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/8f325830-5540-43ac-bc48-e269fe4f2fe1" />


### Step 2 — Check the Docker container status.


<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/181d67cb-a7e2-4ede-81c7-982b3dadf6de" />

### Step 3 — copy sonarqube token url and verify


<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/d49358eb-a254-4aed-9536-b936f9c27db4" />



<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/9c6e38ed-5674-445c-b957-a0a6f758ad4a" />


### Step 4 —   Build successful 

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/c0f3428b-8c60-452c-90a9-7374260a039f" />


### Step 5 —  Run Docker --name sonarqube  On 9000 port 

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/4a754bb2-48e7-46b3-bc26-9ee5bf7a27a2" />


### Step 6 — Start Docker with sonarqube container id

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/f6c0ede0-bb51-4b3e-9a61-3683d85b1d0f" />

## Access the SonarQube Dashboard

**Opened Google Chrome.  
Refreshed the SonarQube web address using the EC2 public IP address and port 9000.  
Accessed the SonarQube dashboard.**


### Step 7 — Open the SonarQube web interface on port 9000.        

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/ab1b95cc-7c7d-44b5-a4d5-20ee3e478b4c" />


## Log in to SonarQube

**Opened the SonarQube login page.  
Entered the default username admin.  
Entered the default password admin.  
Successfully logged in to the SonarQube dashboard.**


### Step 8 — Sign in to the SonarQube Dashboard.         
<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/5212cbb8-12a6-410f-a9b8-819d8dbd8971" />

## Change the Default Password

**After logging in, SonarQube prompted for a password change.  
Entered a new password.  
Saved the updated password to continue using the dashboard.  
after that projects dashboard will be displayed.**




### Step 9 —  Update the initial administrator password.     

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/1b7f330e-d7c7-432f-8000-df6adb273017" />

### Step 10 —  Generate a project analysis token.              

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/8f7874c5-8ceb-48ec-99eb-164f8527130c" />

### Step 11 —  Copy the SonarQube host URL for the scanner configuration.        
<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/b3a1047e-2906-435e-958a-5b0095dddf67" />

### Step 12 —  Configure the scanner token securely.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/029d80a4-c683-4236-8d3b-47072dedce0f" />


### Step 13 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/5ffd6611-3fe1-4679-ac77-ba1008dec8f7" />

### Resolve the Docker Configuration Issue


**Re-executed the SonarQube configuration command.  
Checked the terminal output.  
Executed the required commands in the terminal to continue the SonarQube setup.  
Observed the command execution output.  
Received a successful execution message.**



### Step 14 — Run the Maven clean verify and SonarQube analysis.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/569973a3-c51f-4e43-abce-c78912f4d93e" />



### Step 15 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/28a7c1a0-c6ef-447f-8db9-3a96714f834b" />

### Step 16 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bd21eed7-1b5f-434a-a81e-0e414f34f19f" />

## View Issues in SonarQube

**Refresh the page. 
Opened the Issues section in the SonarQube dashboard.  
Observed the issues identified by SonarQube.  
The dashboard displayed two issues.**

### Step 17 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/18bd6e90-7740-4874-989d-47ebc6547cf6" />


### Step 18 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/7c9f5d87-0344-4976-aadc-8936f7fee011" />


### Step 19 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/2a82679b-7bd9-4ef1-87b0-b732352ee443" />


### Step 20 —  Create or select the project for analysis.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/436be3ca-9553-473a-a6d9-0a397d6ed9d6" />


### Step 21 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="300" alt="image" src="https://github.com/user-attachments/assets/b4e7c731-ab8e-4ad3-a68f-017276f7dd7b" />

## Copy the issue address and open it in nano editor

**correct the issue in the nano editor and save.  
follow the same for all the issues.**


### Step 22 — Review the completed analysis and build result.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bb79a5c6-387e-4dbf-bf38-b5ec6dfbc255" />


### Step 23 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="280" alt="image" src="https://github.com/user-attachments/assets/6d1c16e5-42ac-46af-bebb-7ded05cc84cc" />

### Trainer given task :
**To  fix issues in hackathon-app**

### Step 24 — terminal screen commands

<img width="904" height="358" alt="image" src="https://github.com/user-attachments/assets/957fb60e-e0a9-48c7-a6c7-94f62c02139e" />


### Step 25 — Review the SonarQube 
<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bb861a13-f5ca-4764-bab9-6fbe9473a40a" />


### Step 26 — terminal screen 

<img width="904" height="422" alt="image" src="https://github.com/user-attachments/assets/1ab5dbe7-7f4f-456d-ad99-a8d5cc4868cf" />


### Step 27 —  terminal screen 

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/97776066-8d83-46c5-b36d-867c94488207" />


### Step 28 — terminal screen shown and note the command or result displayed.
<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/670791bf-a7ee-478f-b6e7-d8e84f72be4c" />


### Step 29 — Review the SonarQube 

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/457103e2-faea-420f-a2ac-d5656fee29bc" />

## 9. Good practices
- Keep SonarQube tokens and passwords secret.
- Do not commit credentials or secret configuration files.
- Investigate findings instead of blindly accepting or dismissing them.
- Fix confirmed bugs and vulnerabilities, and document justified exceptions.
- Apply quality profiles and gates consistently.
- Rerun analysis after code changes.
- Restrict access to the SonarQube server and expose only required network ports.

## 10. What I learned
I learned how SonarQube performs static code analysis and helps identify bugs, vulnerabilities, and code smells. I understood the purpose of Quality Profiles and Quality Gates, and followed the practical workflow of starting SonarQube with Docker, configuring a project and token, running Maven analysis, and reviewing the results.

---
