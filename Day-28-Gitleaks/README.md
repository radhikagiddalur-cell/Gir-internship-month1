# Day 28 – GitLeaks: Secret Detection

#### Name: Giddalur Radhika  
#### Student ID: STU-00059  
#### Internship: DevSecOps  
#### Organization: GIR Technologies  

## 1. Introduction

GitLeaks is an open-source secret-scanning tool that checks source code and Git repositories for patterns that may indicate exposed credentials, tokens, passwords, and private keys.

In this practical, I used GitLeaks to scan both `workshop_app` and `hackathon_app`. The objective was to identify possible secret exposures, review findings safely, and understand remediation.

> **Security note:** Never paste real credentials into this README, screenshots, terminal output, GitHub issues, or chat messages. If a real credential is detected, treat it as compromised and revoke or rotate it.

## 2. Objectives

- Understand the risks of committing secrets to source repositories.
- Install and verify GitLeaks.
- Scan the `workshop_app` repository.
- Scan the `hackathon_app` repository.
- Review findings without exposing secret values.
- Understand remediation and verification.

## 3. What Is Secret Detection?

Secret detection identifies sensitive information accidentally included in source code, configuration files, or Git history. Examples include cloud access keys, API tokens, database passwords, private keys, and service credentials.

Exposed credentials may allow unauthorized access to applications, services, or cloud resources.

## 4. What Is GitLeaks?

GitLeaks scans files and Git repositories for patterns associated with secrets. It reports information such as the matching rule, file path, and location so developers can investigate and fix possible exposures.

### Features

- Detects many common secret formats and suspicious credential patterns.
- Scans Git repositories and directories.
- Reports the file and rule associated with a finding.
- Supports redacted output.
- Can be integrated into development and CI workflows.

## 5. How GitLeaks Works

1. Select a repository or directory.
2. Run GitLeaks with the appropriate scan command.
3. Review the rule, file path, and location.
4. Determine whether the finding is genuine or a false positive.
5. Revoke or rotate genuine exposed credentials and replace hardcoded values with secure configuration.
6. Scan again to verify remediation.

## 6. Commonly Exposed Secrets

| Secret type | Description |
|---|---|
| Cloud access key | Identifies an account or identity used for cloud access. |
| Secret access key | Used with an access key to authenticate requests. |
| API token | Allows an application or user to access an API. |
| Database password | Used to authenticate to a database. |
| Private key | Used for authentication or secure communication. |

## 7. Practical Environment

This practical covers two project directories:

```text
projects/
├── workshop_app/
└── hackathon_app/
```

Your actual directory names or locations may differ. Use the correct paths on your EC2 instance.

## 8. Implementation – Install GitLeaks

### Step 1: Connect to the EC2 instance

Open a terminal and connect using the SSH key and public DNS/IP provided for your instance.

```bash
cd ~/Downloads
chmod 400 "your-key.pem"
ssh -i "your-key.pem" ubuntu@YOUR_EC2_PUBLIC_DNS
```

Replace the example key name and host with your own values. Never add your private key to either repository.

**Practical screenshot 1 – SSH connection**

<!-- Add screenshot: images/step-01-ssh-connection.png -->
![SSH connection](images/step-01-ssh-connection.png)

### Step 2: Locate both project directories

```bash
pwd
ls -la
find . -maxdepth 3 -type d \( -name "workshop_app" -o -name "hackathon_app" \)
```

If the projects are elsewhere, navigate to their parent directory first.

**Practical screenshot 2 – Project directories**

<!-- Add screenshot: images/step-02-project-directories.png -->
![Project directories](images/step-02-project-directories.png)

### Step 3: Download GitLeaks

Check the official releases page for the current version and the correct Linux asset:
https://github.com/gitleaks/gitleaks/releases

Example for Linux x86_64 (change the version if needed):

```bash
VERSION="8.30.1"
curl -L -o gitleaks.tar.gz \
  "https://github.com/gitleaks/gitleaks/releases/download/v${VERSION}/gitleaks_${VERSION}_linux_x64.tar.gz"
```

**Practical screenshot 3 – GitLeaks download**

<!-- Add screenshot: images/step-03-download.png -->
![GitLeaks download](images/step-03-download.png)

### Step 4: Extract, install, and verify

```bash
tar -xzf gitleaks.tar.gz gitleaks
sudo install -m 755 gitleaks /usr/local/bin/gitleaks
rm -f gitleaks gitleaks.tar.gz

gitleaks version
gitleaks --help
```

**Practical screenshot 4 – Installation and version**

<!-- Add screenshot: images/step-04-installation.png -->
![GitLeaks installation](images/step-04-installation.png)

## 9. Scan the workshop_app Repository

### Step 5: Navigate to workshop_app

Replace the example path with the actual location of your repository.

```bash
cd /path/to/workshop_app
pwd
git status
```

If `git status` says the directory is not a Git repository, check the path before continuing.

**Practical screenshot 5 – workshop_app directory**

<!-- Add screenshot: images/step-05-workshop-directory.png -->
![workshop_app directory](images/step-05-workshop-directory.png)

### Step 6: Scan workshop_app

Run the scan from the repository root. Redaction helps prevent secret values from appearing in terminal output.

```bash
gitleaks git . --redact --verbose
```

Review the exit status and findings. A non-zero exit status can indicate findings; it does not automatically mean every finding is a genuine active credential.

**Practical screenshot 6 – workshop_app scan**

<!-- Add screenshot: images/step-06-workshop-scan.png -->
![workshop_app scan](images/step-06-workshop-scan.png)

### Step 7: Review workshop_app findings

For each finding, review the rule ID, file path, and line number. Do not copy the secret value into notes or screenshots.

Classify each result as:
- A genuine credential or token.
- A test/example value that is not active.
- A false positive caused by a harmless string.

If a finding is genuine, follow Section 11. Deleting a value from the latest file does not remove it from Git history.

**Practical screenshot 7 – Redacted findings**

<!-- Add screenshot with secret values hidden: images/step-07-workshop-findings.png -->
![Redacted workshop_app findings](images/step-07-workshop-findings.png)

## 10. Scan the hackathon_app Repository

### Step 8: Navigate to hackathon_app

```bash
cd /path/to/hackathon_app
pwd
git status
```

Use the actual path on your instance. If both repositories are in a common parent folder, navigate to that parent and then into `hackathon_app`.

**Practical screenshot 8 – hackathon_app directory**

<!-- Add screenshot: images/step-08-hackathon-directory.png -->
![hackathon_app directory](images/step-08-hackathon-directory.png)

### Step 9: Scan hackathon_app

```bash
gitleaks git . --redact --verbose
```

This scans the Git repository, including its history. Review the reported file paths and rules without exposing secret values.

**Practical screenshot 9 – hackathon_app scan**

<!-- Add screenshot: images/step-09-hackathon-scan.png -->
![hackathon_app scan](images/step-09-hackathon-scan.png)

### Step 10: Review hackathon_app findings

Classify each result as a genuine secret, a test/example value, or a false positive. Record only safe details such as the rule ID and file path.

**Practical screenshot 10 – Redacted findings**

<!-- Add screenshot with secret values hidden: images/step-10-hackathon-findings.png -->
![Redacted hackathon_app findings](images/step-10-hackathon-findings.png)

## 11. Remediation of Detected Secrets

### Step 11: Revoke or rotate genuine exposed credentials

If a finding is a real credential:

1. Revoke or disable the exposed credential with the service provider.
2. Create a replacement credential through the provider's secure process.
3. Update application configuration using an approved secrets manager or environment variables.
4. Review access logs where appropriate.
5. Never put the replacement credential in source code or commit it to Git.

Treat a credential as compromised even if the repository is private or the value has already been deleted from the latest version.

### Step 12: Remove hardcoded values from application code

Application code should read configuration from the runtime environment or an approved secrets manager instead of containing real credentials.

Example only:

```bash
# Set a placeholder at runtime; do not commit a real value.
export SERVICE_API_TOKEN="replace-at-runtime"
```

For Java applications, read configuration from environment-based settings or a secrets manager.

Add local secret/configuration files to `.gitignore` where appropriate:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
```

Keep `.env.example` limited to variable names and safe placeholders. Do not ignore files blindly if the project needs safe templates or public certificates.

**Practical screenshot 11 – Safe configuration changes**

<!-- Add screenshot: images/step-11-remediation.png -->
![Safe configuration changes](images/step-11-remediation.png)

### Step 13: Scan both repositories again

After remediation, repeat the scan from each repository root.

For `workshop_app`:

```bash
cd /path/to/workshop_app
gitleaks git . --redact --verbose
```

For `hackathon_app`:

```bash
cd /path/to/hackathon_app
gitleaks git . --redact --verbose
```

If findings remain, investigate them. A clean scan is useful evidence, but it does not prove that credentials were never exposed elsewhere or that a credential is still valid. Confirm that genuine credentials have been revoked or rotated.

**Practical screenshot 12 – Final workshop_app scan**

<!-- Add screenshot: images/step-12-workshop-final-scan.png -->
![Final workshop_app scan](images/step-12-workshop-final-scan.png)

**Practical screenshot 13 – Final hackathon_app scan**

<!-- Add screenshot: images/step-13-hackathon-final-scan.png -->
![Final hackathon_app scan](images/step-13-hackathon-final-scan.png)

## 12. Useful GitLeaks Commands

| Command | Purpose |
|---|---|
| `gitleaks version` | Displays the installed version. |
| `gitleaks --help` | Displays command help. |
| `gitleaks git . --redact` | Scans a Git repository and redacts secret values in output. |
| `gitleaks dir . --redact` | Scans files in a directory. |
| `gitleaks git . --redact --verbose` | Runs a verbose Git repository scan with redaction. |

Use `gitleaks git` for a Git repository/history scan and `gitleaks dir` for a directory scan. Check `gitleaks --help` if your installed version uses different command options.

## 13. Important Security Practices

- Never commit passwords, access keys, tokens, or private keys.
- Use environment variables or a secrets manager for runtime configuration.
- Revoke or rotate credentials that have been exposed.
- Keep `.env` files and private keys out of version control.
- Review findings before dismissing them.
- Avoid sharing unredacted scan reports or screenshots.
- Consider adding secret scanning to CI/CD.

## 14. Conclusion

In this practical, I learned how GitLeaks helps identify possible secrets in source repositories. I installed GitLeaks and used it to scan both `workshop_app` and `hackathon_app`. I learned how to review redacted findings, distinguish genuine secrets from false positives, and understand the remediation process.

This activity improved my understanding of secret detection, credential protection, and secure development practices in DevSecOps.

---

**Practical evidence:** Add your own screenshots in the marked locations. Create an `images` folder beside this README and use the filenames shown above, or update the Markdown image paths to match your uploaded screenshots. Before committing, make sure all terminal screenshots hide credentials, tokens, and private keys.
