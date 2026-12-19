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

## 6. Practical workflow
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


### Step 2 — Check the Docker container status.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/8f325830-5540-43ac-bc48-e269fe4f2fe1" />


### Step 3 — 

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/181d67cb-a7e2-4ede-81c7-982b3dadf6de" />


### Step 4 — 

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/d49358eb-a254-4aed-9536-b936f9c27db4" />


### Step 5 —
<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/9c6e38ed-5674-445c-b957-a0a6f758ad4a" />


### Step 6 — Create or select the project for analysis.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/c0f3428b-8c60-452c-90a9-7374260a039f" />


### Step 7 — Generate a project analysis token.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/4a754bb2-48e7-46b3-bc26-9ee5bf7a27a2" />


### Step 8 — Copy the SonarQube host URL for the scanner configuration.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/f6c0ede0-bb51-4b3e-9a61-3683d85b1d0f" />


### Step 9 — Open the SonarQube web interface on port 9000.        Configure the project key and project name.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/ab1b95cc-7c7d-44b5-a4d5-20ee3e478b4c" />


### Step 10 — Sign in to the SonarQube Dashboard.          Configure the scanner token securely.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/5212cbb8-12a6-410f-a9b8-819d8dbd8971" />

### Step 11 —  Update the initial administrator password.     Run the Maven clean verify and SonarQube analysis.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/1b7f330e-d7c7-432f-8000-df6adb273017" />

### Step 12 — Review the completed analysis and build result.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/8f7874c5-8ceb-48ec-99eb-164f8527130c" />

### Step 13 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/b3a1047e-2906-435e-958a-5b0095dddf67" />

### Step 14 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/029d80a4-c683-4236-8d3b-47072dedce0f" />


### Step 15 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/5ffd6611-3fe1-4679-ac77-ba1008dec8f7" />

### Step 16 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/569973a3-c51f-4e43-abce-c78912f4d93e" />


### Step 17 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/28a7c1a0-c6ef-447f-8db9-3a96714f834b" />

### Step 18 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bd21eed7-1b5f-434a-a81e-0e414f34f19f" />


### Step 19 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/18bd6e90-7740-4874-989d-47ebc6547cf6" />


### Step 20 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/7c9f5d87-0344-4976-aadc-8936f7fee011" />


### Step 21 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/2a82679b-7bd9-4ef1-87b0-b732352ee443" />


### Step 22 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/436be3ca-9553-473a-a6d9-0a397d6ed9d6" />


### Step 23 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bb79a5c6-387e-4dbf-bf38-b5ec6dfbc255" />


### Step 24 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="300" alt="image" src="https://github.com/user-attachments/assets/b4e7c731-ab8e-4ad3-a68f-017276f7dd7b" />


### Step 25 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="280" alt="image" src="https://github.com/user-attachments/assets/6d1c16e5-42ac-46af-bebb-7ded05cc84cc" />

### Trainer given task :
**To  fix issues in hackathon-app**

### Step 26 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="358" alt="image" src="https://github.com/user-attachments/assets/957fb60e-e0a9-48c7-a6c7-94f62c02139e" />


### Step 27 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bb861a13-f5ca-4764-bab9-6fbe9473a40a" />


### Step 28 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="422" alt="image" src="https://github.com/user-attachments/assets/1ab5dbe7-7f4f-456d-ad99-a8d5cc4868cf" />


### Step 29 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/97776066-8d83-46c5-b36d-867c94488207" />


### Step 30 — Review the SonarQube or terminal screen shown and note the command or result displayed.
<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/670791bf-a7ee-478f-b6e7-d8e84f72be4c" />


### Step 31 — Review the SonarQube or terminal screen shown and note the command or result displayed.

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
