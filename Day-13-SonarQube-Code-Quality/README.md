# Day 13 · SonarQube — Code Quality Analysis
**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 14 December 2026  
**Topics:** SonarQube · Code smells · Bugs · Vulnerabilities · Quality profiles · Quality gates


## Overview :-
This session introduced SonarQube and how automated static code analysis helps improve software quality. The trainer explained the concepts in detail and demonstrated the practical workflow using SonarQube Community, Docker, a project analysis token, and a Java/Maven project.

## Learning outcomes :-
- Understand static code analysis.
- Interpret code quality findings.
- Understand quality profiles and quality gates.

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


### Screenshot 2 — Check the Docker container status.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/cdf8658b-3b7b-4ea2-b082-312d29698f71" />


### Screenshot 3 — Open the SonarQube web interface on port 9000.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/08636818-850e-48d5-b364-01e58f84f30e" />


### Screenshot 4 — Sign in to the SonarQube dashboard.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bc7c5a8b-b113-4b45-8cf9-904c89b40813" />


### Screenshot 5 — Update the initial administrator password.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/9c6e38ed-5674-445c-b957-a0a6f758ad4a" />


### Screenshot 6 — Create or select the project for analysis.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/9f90dc26-7bb7-4c8f-8d6d-93472750e727" />


### Screenshot 7 — Generate a project analysis token.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/a6305801-cd12-433c-ac26-a4b89c6222a3" />


### Screenshot 8 — Copy the SonarQube host URL for the scanner configuration.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/38933f4d-2c19-4c0f-ba41-2b90a2133fa8" />


### Screenshot 9 — Configure the project key and project name.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/33f218d6-641c-44e4-ab91-2333220bb751" />


### Screenshot 10 — Configure the scanner token securely.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bdc37bba-bcc7-4afb-bebd-b57ec3299ace" />

### Screenshot 11 — Run the Maven clean verify and SonarQube analysis.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/f41b3642-3ece-4d33-b723-abb41a1a126c" />


### Screenshot 12 — Review the completed analysis and build result.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/c99dca2d-197f-45d1-b4cf-26d334b33843" />


### Screenshot 13 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/d90d1b30-d095-474c-a056-c64470072772" />

### Screenshot 14 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/1837ab1a-9002-44b3-943e-588b9a6b1ccb" />


### Screenshot 15 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/5466432c-03c3-4d75-bcb1-99dd4200da74" />


### Screenshot 16 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/569973a3-c51f-4e43-abce-c78912f4d93e" />


### Screenshot 17 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/28a7c1a0-c6ef-447f-8db9-3a96714f834b" />

### Screenshot 18 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bd21eed7-1b5f-434a-a81e-0e414f34f19f" />


### Screenshot 19 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/18bd6e90-7740-4874-989d-47ebc6547cf6" />


### Screenshot 20 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/7c9f5d87-0344-4976-aadc-8936f7fee011" />


### Screenshot 21 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/2a82679b-7bd9-4ef1-87b0-b732352ee443" />


### Screenshot 22 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/436be3ca-9553-473a-a6d9-0a397d6ed9d6" />


### Screenshot 23 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bb79a5c6-387e-4dbf-bf38-b5ec6dfbc255" />


### Screenshot 24 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="300" alt="image" src="https://github.com/user-attachments/assets/b4e7c731-ab8e-4ad3-a68f-017276f7dd7b" />


### Screenshot 25 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="280" alt="image" src="https://github.com/user-attachments/assets/6d1c16e5-42ac-46af-bebb-7ded05cc84cc" />

### Trainer given task :
**To  fix issues in hackathon-app**

### Screenshot 26 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="358" alt="image" src="https://github.com/user-attachments/assets/957fb60e-e0a9-48c7-a6c7-94f62c02139e" />


### Screenshot 27 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/bb861a13-f5ca-4764-bab9-6fbe9473a40a" />


### Screenshot 28 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="422" alt="image" src="https://github.com/user-attachments/assets/1ab5dbe7-7f4f-456d-ad99-a8d5cc4868cf" />


### Screenshot 29 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/670791bf-a7ee-478f-b6e7-d8e84f72be4c" />


### Screenshot 30 — Review the SonarQube or terminal screen shown and note the command or result displayed.

<img width="904" height="588" alt="image" src="https://github.com/user-attachments/assets/97776066-8d83-46c5-b36d-867c94488207" />

### Screenshot 31 — Review the SonarQube or terminal screen shown and note the command or result displayed.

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
**Day:** 13  
**Topic:** SonarQube — Code Quality Analysis  
**Tool:** SonarQube Community
