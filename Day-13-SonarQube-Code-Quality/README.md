# Day 13 · SonarQube — Code Quality Analysis

## Overview
This session introduced SonarQube and how automated static code analysis helps improve software quality. The trainer explained the concepts in detail and demonstrated the practical workflow using SonarQube Community, Docker, a project analysis token, and a Java/Maven project.

## Learning outcomes
- Understand static code analysis.
- Interpret code quality findings.
- Understand quality profiles and quality gates.

## Topics
**SonarQube · Code smells · Bugs · Vulnerabilities · Quality profiles · Quality gates**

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

## 8. Practical screenshots — original report order

The following screenshots were extracted from the uploaded Day 13 report in embedded-image order. Relative image links are included so GitHub can display them directly.

### Screenshot 1 — Start the SonarQube Community container using Docker.

![Day 13 practical screenshot 1](screenshots/practical-screenshot-01.png)

### Screenshot 2 — Check the Docker container status.

![Day 13 practical screenshot 2](screenshots/practical-screenshot-02.png)

### Screenshot 3 — Open the SonarQube web interface on port 9000.

![Day 13 practical screenshot 3](screenshots/practical-screenshot-03.png)

### Screenshot 4 — Sign in to the SonarQube dashboard.

![Day 13 practical screenshot 4](screenshots/practical-screenshot-04.png)

### Screenshot 5 — Update the initial administrator password.

![Day 13 practical screenshot 5](screenshots/practical-screenshot-05.png)

### Screenshot 6 — Create or select the project for analysis.

![Day 13 practical screenshot 6](screenshots/practical-screenshot-06.png)

### Screenshot 7 — Generate a project analysis token.

![Day 13 practical screenshot 7](screenshots/practical-screenshot-07.png)

### Screenshot 8 — Copy the SonarQube host URL for the scanner configuration.

![Day 13 practical screenshot 8](screenshots/practical-screenshot-08.png)

### Screenshot 9 — Configure the project key and project name.

![Day 13 practical screenshot 9](screenshots/practical-screenshot-09.png)

### Screenshot 10 — Configure the scanner token securely.

![Day 13 practical screenshot 10](screenshots/practical-screenshot-10.png)

### Screenshot 11 — Run the Maven clean verify and SonarQube analysis.

![Day 13 practical screenshot 11](screenshots/practical-screenshot-11.png)

### Screenshot 12 — Review the completed analysis and build result.

![Day 13 practical screenshot 12](screenshots/practical-screenshot-12.png)

### Screenshot 13 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 13](screenshots/practical-screenshot-13.png)

### Screenshot 14 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 14](screenshots/practical-screenshot-14.png)

### Screenshot 15 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 15](screenshots/practical-screenshot-15.png)

### Screenshot 16 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 16](screenshots/practical-screenshot-16.png)

### Screenshot 17 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 17](screenshots/practical-screenshot-17.png)

### Screenshot 18 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 18](screenshots/practical-screenshot-18.png)

### Screenshot 19 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 19](screenshots/practical-screenshot-19.png)

### Screenshot 20 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 20](screenshots/practical-screenshot-20.png)

### Screenshot 21 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 21](screenshots/practical-screenshot-21.png)

### Screenshot 22 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 22](screenshots/practical-screenshot-22.png)

### Screenshot 23 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 23](screenshots/practical-screenshot-23.png)

### Screenshot 24 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 24](screenshots/practical-screenshot-24.png)

### Screenshot 25 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 25](screenshots/practical-screenshot-25.png)

### Screenshot 26 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 26](screenshots/practical-screenshot-26.png)

### Screenshot 27 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 27](screenshots/practical-screenshot-27.png)

### Screenshot 28 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 28](screenshots/practical-screenshot-28.png)

### Screenshot 29 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 29](screenshots/practical-screenshot-29.png)

### Screenshot 30 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 30](screenshots/practical-screenshot-30.png)

### Screenshot 31 — Review the SonarQube or terminal screen shown and note the command or result displayed.

![Day 13 practical screenshot 31](screenshots/practical-screenshot-31.png)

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
