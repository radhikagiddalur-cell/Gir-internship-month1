#### Name: Giddalur Radhika  
#### Student ID: STU-00059  
#### Internship: DevSecOps  
#### Organization: GIR Technologies  

# DevSecOps Internship – Day 29 & Day 30

This single README documents both practical sessions: **Day 29 – OWASP Dependency-Check** and **Day 30 – Trivy Vulnerability Scanning**. Add the screenshots to the shared `images/` folder using the exact filenames shown in each section.

---

# Day 29 – OWASP Dependency-Check

## 1. Introduction
OWASP Dependency-Check is an open-source Software Composition Analysis (SCA) tool. It examines application dependencies and checks whether they are associated with publicly known vulnerabilities, commonly identified by CVE records. This practical uses the Maven plugin to inspect a Java project and generate a report.

## 2. Objectives
- Understand third-party dependencies and dependency-related risks.
- Run OWASP Dependency-Check against a Maven application.
- Read the generated HTML vulnerability report.
- Understand CVE identifiers, severity, and remediation.
- Run a second scan after reviewing or updating dependencies.

## 3. Important Concepts

| Term | Meaning |
|---|---|
| Dependency | An external library or package used by an application. |
| SCA | Software Composition Analysis; examines third-party components and their risks. |
| CVE | A public identifier assigned to a known vulnerability. |
| NVD | National Vulnerability Database, a source of vulnerability information. |
| CVSS | A scoring system used to communicate vulnerability severity. |
| False positive | A reported match that is not actually a vulnerable component in the project. |
| Remediation | Updating, replacing, or otherwise addressing an affected dependency. |

## 4. Practical Environment
The commands assume a Java project built with Maven and a Linux/Ubuntu EC2 instance. Run the scan from the directory containing `pom.xml`.

```text
project/
├── pom.xml
├── src/
└── ...
```

If your project uses Gradle, do not run the Maven command; use the appropriate Gradle integration or Dependency-Check CLI.

## 5. Implementation – Step by Step

### Step 1: Connect to the EC2 instance
Open a terminal and connect using your own SSH key and instance host details.

```bash
chmod 400 "your-key.pem"
ssh -i "your-key.pem" ubuntu@YOUR_EC2_PUBLIC_DNS
whoami
hostname
pwd
```

Replace the example key and host. Never display or upload the private key itself.

**Screenshot:** Successful SSH connection and terminal prompt.

<!-- Add screenshot: images/day29-step-01-ssh.png -->
![Step 1 – SSH connection](images/step-01-ssh.png)

### Step 2: Locate the Maven application
Navigate to the project directory and list its files.

```bash
pwd
ls -la
cd /path/to/your-maven-project
ls -la
test -f pom.xml && echo "pom.xml found" || echo "pom.xml not found"
```

If `pom.xml` is not found, navigate to the correct Maven project root.

**Screenshot:** Project directory listing with `pom.xml` visible.

<!-- Add screenshot: images/day29-step-02-project-folder.png -->
![Step 2 – Maven project folder](images/step-02-project-folder.png)

### Step 3: Check Java and Maven
Dependency-Check's Maven integration runs as part of a Maven build.

```bash
java -version
mvn -version
```

If either command is unavailable, configure the required tool using your approved environment setup.

**Screenshot:** Java and Maven version output.

<!-- Add screenshot: images/day29-step-03-java-maven-version.png -->
![Step 3 – Java and Maven versions](images/step-03-java-maven-version.png)

### Step 4: Review project dependencies
Inspect the dependency declarations and resolved dependency tree.

```bash
grep -n -A4 -B2 "<dependencies>" pom.xml
mvn dependency:tree
```

A transitive dependency is a library included because another dependency requires it.

**Screenshot:** A useful section of the dependency tree. Hide credentials or private repository settings.

<!-- Add screenshot: images/day29-step-04-dependency-tree.png -->
![Step 4 – Maven dependency tree](images/step-04-dependency-tree.png)

### Step 5: Run OWASP Dependency-Check
From the directory containing `pom.xml`, run:

```bash
mvn org.owasp:dependency-check-maven:check
```

Maven may download the plugin and vulnerability data. The first scan can take longer. Wait for the command to finish and review the build output.

**Screenshot:** Scan command and completed Maven output.

<!-- Add screenshot: images/day29-step-05-dependency-check-scan.png -->
![Step 5 – Dependency-Check scan](images/step-05-dependency-check-scan.png)

### Step 6: Locate the generated report
The report is normally written under `target`.

```bash
ls -lh target
find target -maxdepth 2 -iname "*dependency-check*"
```

The HTML report is commonly named `target/dependency-check-report.html`. If it is missing, inspect Maven output for errors and confirm the scan completed.

**Screenshot:** Terminal showing the generated report filename.

<!-- Add screenshot: images/day29-step-06-report-location.png -->
![Step 6 – Report location](images/step-06-report-location.png)

### Step 7: Open and understand the HTML report
Open `target/dependency-check-report.html` in a browser. Review:
- Summary: overall scan counts and findings.
- Dependencies: libraries identified by the scanner.
- Vulnerabilities: CVE identifiers associated with components.
- Severity/CVSS: reported risk score and severity.
- Evidence: information used to identify a component.

A finding is not automatically proof that the application is exploitable. Confirm the dependency identity, affected version, and applicability.

**Screenshot:** Report summary and a dependency detail section.

<!-- Add screenshot: images/day29-step-07-html-report.png -->
![Step 7 – HTML report](images/step-07-html-report.png)

### Step 8: Review a vulnerability finding
For a finding, record safe details such as library name, detected version, CVE, severity/CVSS, and suggested fixed version. If no vulnerabilities are reported, record the actual result; do not invent a finding.

**Screenshot:** A report entry showing dependency, CVE, and severity.

<!-- Add screenshot: images/day29-step-08-finding-details.png -->
![Step 8 – Finding details](images/step-08-finding-details.png)

### Step 9: Plan remediation
For a confirmed vulnerable dependency:
1. Check the library's official release notes and security advisory.
2. Identify a supported fixed version compatible with the application.
3. Update the version in `pom.xml` or dependency management.
4. Run the project's tests and build.
5. Check whether a vulnerable transitive dependency remains.

Example verification command:

```bash
mvn clean verify
```

Do not choose a version blindly. Confirm compatibility and follow the project's change process.

**Screenshot:** Actual safe dependency change or successful build/test output. If no update was needed, show the review decision instead.

<!-- Add screenshot: images/day29-step-09-remediation-build.png -->
![Step 9 – Remediation and build](images/step-09-remediation-build.png)

### Step 10: Run Dependency-Check again
After approved changes, repeat the scan:

```bash
mvn org.owasp:dependency-check-maven:check
```

Open the newly generated report and compare it with the earlier report. Check whether the finding was resolved, reduced, or remains.

**Screenshot:** Second scan output and updated report summary.

<!-- Add screenshot: images/day29-step-10-rescan.png -->
![Step 10 – Dependency-Check rescan](images/step-10-rescan.png)

## 6. Troubleshooting
- **`pom.xml` not found:** Move to the Maven project root.
- **`mvn: command not found`:** Maven is not installed or not on `PATH`.
- **First scan is slow:** Initial vulnerability-data downloads can take time.
- **NVD/API errors:** Check network access and current plugin configuration. Store any NVD API key securely; never commit it or show it in screenshots.
- **Build fails after an update:** Review compatibility and test output.
- **Possible false positive:** Validate component evidence before suppressing a finding.

## 7. Role in DevSecOps
Dependency-Check can be run locally and integrated into CI/CD pipelines. Automated dependency analysis helps teams detect known vulnerable third-party components earlier in the software delivery lifecycle.

## 8. Conclusion
In this practical, I learned how OWASP Dependency-Check examines Maven dependencies and generates a vulnerability report. I learned to locate dependency information, review CVE and severity details, understand remediation, and repeat the scan after approved changes.

---
**Screenshot instructions:** Add your own practical screenshots to the `images` folder using the exact filenames above. Redact API keys, passwords, tokens, private keys, and confidential information before committing.

---

# Day 30 – Trivy: Vulnerability Scanning

## 1. Introduction
Trivy is an open-source security scanner used to identify known vulnerabilities in software components. It can scan container images, filesystems, repositories, and other supported targets. This practical focuses on scanning a Docker container image and understanding package vulnerabilities.

## 2. Objectives
- Understand container images and image scanning.
- Install and verify Trivy on a Linux instance.
- Build or identify an application container image.
- Scan the image with Trivy.
- Review package, CVE, severity, and fixed-version information.
- Understand remediation and perform a follow-up scan.

## 3. Important Concepts

| Term | Meaning |
|---|---|
| Container image | A packaged template containing application code, libraries, and runtime files. |
| Container | A running instance created from an image. |
| Vulnerability | A weakness in a software component that may affect security. |
| CVE | A public identifier for a known vulnerability. |
| Severity | Reported risk level, such as HIGH or CRITICAL. |
| Fixed version | A package version in which a known vulnerability is addressed, when available. |
| Image tag | A label used to identify a particular image version. |

## 4. Trivy Severity Levels
- **CRITICAL:** Highest severity category; investigate and prioritize immediately.
- **HIGH:** Serious issue requiring prompt review.
- **MEDIUM:** Moderate severity; assess and plan remediation.
- **LOW:** Lower severity; review according to project policy.
- **UNKNOWN:** Severity has not been determined.

Severity alone does not establish exploitability. Consider the package, affected version, usage, exposure, and available fix.

## 5. Practical Environment
This practical assumes an Ubuntu/Linux EC2 instance and Docker access. Use an application image you are authorized to build and scan.

```text
application-project/
├── Dockerfile
├── pom.xml
├── src/
└── ...
```

If your trainer already provided an image, use its actual name and tag instead of rebuilding it.

## 6. Implementation – Step by Step

### Step 1: Connect to the EC2 instance
Connect using your own SSH key and instance host details.

```bash
chmod 400 "your-key.pem"
ssh -i "your-key.pem" ubuntu@YOUR_EC2_PUBLIC_DNS
whoami
hostname
pwd
```

Never display the private key itself.

**Screenshot:** Successful SSH login and terminal prompt.

<!-- Add screenshot: images/day30-step-01-ssh.png -->
![Step 1 – SSH connection](images/step-01-ssh.png)

### Step 2: Check Docker availability
Run:

```bash
docker --version
docker info
```

If Docker is unavailable, follow your trainer's or organization's approved setup. Permission errors mean your account may not be authorized to access the Docker daemon; use the approved access method.

**Screenshot:** Docker version and successful Docker info summary.

<!-- Add screenshot: images/day30-step-02-docker-check.png -->
![Step 2 – Docker check](images/step-02-docker-check.png)

### Step 3: Locate the application and Dockerfile
Navigate to the application directory:

```bash
cd /path/to/your-application
pwd
ls -la
test -f Dockerfile && echo "Dockerfile found" || echo "Dockerfile not found"
```

If no Dockerfile exists, use the Dockerfile supplied or approved for the practical.

**Screenshot:** Application directory listing and Dockerfile presence.

<!-- Add screenshot: images/day30-step-03-project-dockerfile.png -->
![Step 3 – Project and Dockerfile](images/step-03-project-dockerfile.png)

### Step 4: Build the Docker image
From the directory containing the Dockerfile, build the image:

```bash
docker build -t workshop-app:day30 .
```

The final dot means Docker uses the current directory as the build context. Wait for the build to complete. If an image was already provided, skip this step and use that image.

**Screenshot:** Completed Docker build output.

<!-- Add screenshot: images/day30-step-04-docker-build.png -->
![Step 4 – Docker image build](images/step-04-docker-build.png)

### Step 5: Confirm the image exists
List local images and inspect the image metadata:

```bash
docker images
docker image inspect workshop-app:day30 --format '{{.Id}} {{.Os}}/{{.Architecture}}'
```

Confirm the image name and tag match the one you intend to scan.

**Screenshot:** Image list showing the image name and tag.

<!-- Add screenshot: images/day30-step-05-image-list.png -->
![Step 5 – Local image list](images/step-05-image-list.png)

### Step 6: Install Trivy
Follow the official installation instructions for your OS:
https://trivy.dev/latest/getting-started/installation/

For Ubuntu/Debian, the official install script can be downloaded as follows:

```bash
sudo apt-get update
sudo apt-get install -y wget
wget -qO trivy-install.sh https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh
```

Review the downloaded script according to your organization's software-installation policy before executing it. Then run:

```bash
sudo sh trivy-install.sh
rm -f trivy-install.sh
```

If this script is not suitable for your environment, use the official installation page to select the correct package and architecture.

**Screenshot:** Installation command and successful completion.

<!-- Add screenshot: images/day30-step-06-trivy-install.png -->
![Step 6 – Trivy installation](images/step-06-trivy-install.png)

### Step 7: Verify Trivy installation
Run:

```bash
trivy --version
trivy --help
```

The version command should display the installed release; help displays available options.

**Screenshot:** Trivy version output.

<!-- Add screenshot: images/day30-step-07-trivy-version.png -->
![Step 7 – Trivy version](images/step-07-trivy-version.png)

### Step 8: Run the first container image scan
Scan the image built earlier:

```bash
trivy image workshop-app:day30
```

Trivy may download or update its vulnerability database during the first run. Wait for completion. Review package names, installed versions, CVE identifiers, severity, and fixed versions where available.

**Screenshot:** Completed scan output with image name and summary visible. Redact confidential information.

<!-- Add screenshot: images/day30-step-08-first-image-scan.png -->
![Step 8 – First Trivy image scan](images/step-08-first-image-scan.png)

### Step 9: Filter HIGH and CRITICAL findings
Run:

```bash
trivy image --severity HIGH,CRITICAL workshop-app:day30
```

This filters the displayed findings by severity. It does not mean MEDIUM or LOW findings do not exist.

**Screenshot:** Filtered scan output and summary.

<!-- Add screenshot: images/day30-step-09-severity-scan.png -->
![Step 9 – Severity-filtered scan](images/step-09-severity-scan.png)

### Step 10: Save a JSON report
Save a report for later review:

```bash
trivy image --format json --output trivy-report.json workshop-app:day30
ls -lh trivy-report.json
```

The report may contain internal paths and package details. Review it before sharing or committing it; do not commit confidential scan data.

**Screenshot:** Command and confirmation that the report file exists.

<!-- Add screenshot: images/day30-step-10-json-report.png -->
![Step 10 – JSON report](images/step-10-json-report.png)

### Step 11: Understand the findings
For each relevant finding, review:
- CVE identifier, if available.
- Package or library name.
- Installed package version.
- Fixed version, if available.
- Severity.
- Target image and operating-system package context.

If no vulnerabilities are reported, record the actual result. Do not invent findings or alter scan output.

**Screenshot:** Representative finding showing package, CVE, installed version, fixed version, and severity. Hide confidential details.

<!-- Add screenshot: images/day30-step-11-finding-details.png -->
![Step 11 – Vulnerability details](images/step-11-finding-details.png)

### Step 12: Understand remediation
For a genuine vulnerability:
1. Confirm the affected package and installed version.
2. Review the advisory and fixed version reported by Trivy.
3. Update the base image or application dependency to a supported version.
4. Rebuild the Docker image so updated packages are included.
5. Scan again and compare the findings.

Make durable changes in the Dockerfile, base image, or dependency definitions. Do not rely on modifying a running container because those changes may be lost when it is recreated.

**Screenshot:** Actual Dockerfile/base-image or dependency update, if one was required. Do not invent a change.

<!-- Add screenshot: images/day30-step-12-remediation.png -->
![Step 12 – Remediation](images/step-12-remediation.png)

### Step 13: Rebuild and scan again
After approved changes, rebuild:

```bash
docker build -t workshop-app:day30 .
```

Run the follow-up scan:

```bash
trivy image --severity HIGH,CRITICAL workshop-app:day30
```

Compare the new results with the first scan. Record whether findings were fixed, remain present, or changed.

**Screenshot:** Rebuild completion and follow-up scan summary.

<!-- Add screenshot: images/day30-step-13-rescan.png -->
![Step 13 – Trivy rescan](images/step-13-rescan.png)

## 7. Useful Trivy Commands

| Command | Purpose |
|---|---|
| `trivy --version` | Displays installed version. |
| `trivy image IMAGE:TAG` | Scans a container image. |
| `trivy image --severity HIGH,CRITICAL IMAGE:TAG` | Displays HIGH and CRITICAL findings. |
| `trivy image --format json -o report.json IMAGE:TAG` | Saves a JSON scan report. |
| `trivy image --help` | Displays image-scanning options. |

Replace `IMAGE:TAG` with the actual image name and tag used in your practical.

## 8. Troubleshooting
- **Image not found:** Check `docker images` and confirm the image name/tag.
- **Docker permission denied:** Use the access method approved for your instance.
- **First scan takes time:** Trivy may need to download its vulnerability database.
- **Network/database error:** Check network access and consult official Trivy documentation.
- **No fixed version shown:** A fix may not yet be available; review the advisory and follow your security team's risk process.
- **Unexpected finding:** Confirm package identity and applicability before deciding on remediation.

## 9. Role in DevSecOps
Trivy can be integrated into CI/CD pipelines to scan container images before they are published or deployed. Teams can define severity thresholds and policies so important findings are reviewed at the appropriate stage.

## 10. Conclusion
In this practical, I learned how to install Trivy, identify a Docker image, scan it for known vulnerabilities, and understand the reported CVE and severity information. I also learned how to save a report, plan remediation, rebuild an image, and perform a follow-up scan.

---
**Screenshot instructions:** Add your own practical screenshots to the `images` folder using the exact filenames above. Redact credentials, tokens, private keys, and confidential details before committing.
