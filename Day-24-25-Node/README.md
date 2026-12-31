# Day 24 & 25 – Node.js and Nexus Repository Manager

**Name:** Giddalur Radhika  
**ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Node.js and Nexus Repository Manager

---

## Introduction

This practical covers two important tools used in application development and DevSecOps:

1. **Node.js** – a JavaScript runtime that allows JavaScript code to run outside a web browser. It is commonly used to build backend services, APIs, command-line tools, and automation scripts.
2. **Nexus Repository Manager** – a repository management platform used to store, organize, and distribute application packages and build artifacts. It can host private packages and proxy packages from public registries.

Node.js helps developers create and run applications, while Nexus helps teams manage and share the packages produced during development. In this practical, Node.js is installed on an Ubuntu machine, a small Node.js application is created and tested, and an npm package is configured for publishing to a Nexus npm hosted repository.

## 1. What is Node.js?

Node.js is an open-source, cross-platform JavaScript runtime built on the V8 JavaScript engine. It provides an environment for running JavaScript on a server or local machine without requiring a browser.

Node.js uses an event-driven, non-blocking I/O model. This makes it suitable for applications that handle many network requests and input/output operations.

### Key Features of Node.js

- **JavaScript runtime:** Runs JavaScript outside a web browser.
- **Asynchronous operations:** Supports non-blocking input/output operations.
- **NPM:** Includes npm, a package manager used to install and manage JavaScript packages.
- **Cross-platform:** Runs on Linux, Windows, and macOS.
- **Large ecosystem:** Provides access to many reusable open-source packages.
- **Suitable for APIs:** Commonly used to build backend applications and REST APIs.

## 2. What is Nexus Repository Manager?

Nexus Repository Manager is a repository management tool developed by Sonatype. It stores and manages software components such as npm packages, Maven artifacts, Docker images, and other supported package formats.

For Node.js projects, Nexus can be configured with npm repositories.

### Types of Nexus Repositories

- **Hosted repository:** Stores packages published by your organization. For example, an npm hosted repository can store an internal Node.js package.
- **Proxy repository:** Caches packages from a remote registry such as the public npm registry.
- **Group repository:** Combines hosted and proxy repositories behind one URL, making it easier for developers to download packages from a single endpoint.

### Key Benefits of Nexus

- Centralized storage for packages and build artifacts.
- Private package hosting for internal projects.
- Proxy caching for remote packages.
- Controlled access through user permissions.
- Reusable and traceable dependencies across projects.
- Integration with CI/CD tools such as Jenkins.

## 3. Objective of the Practical

- Install Node.js and npm on an Ubuntu machine.
- Verify the installed versions.
- Create a basic Node.js application.
- Run and test the application.
- Understand npm package configuration.
- Access Nexus Repository Manager.
- Create or identify npm hosted, proxy, and group repositories.
- Configure npm to use Nexus.
- Publish a sample package to the Nexus hosted repository.
- Verify that the package is available in Nexus.

---

# Practical Implementation – Day 24: Node.js

## Prerequisites

Before starting, make sure you have:

- An Ubuntu Linux machine or an Ubuntu EC2 instance.
- SSH access to the machine.
- A user account with `sudo` privileges.
- Internet access to download Node.js packages.
- A terminal application such as Windows Terminal, PuTTY, or the terminal in VS Code.

> **Note:** The commands below use Ubuntu/Debian package tools. The exact Node.js version available through the default operating-system repository can vary. For a consistent modern version, use an approved NodeSource setup or the Node.js version manager already prescribed by your organization. Do not mix installation methods without a reason.

## Step 1: Connect to the Ubuntu Machine

1. Open your terminal application.
2. Connect to the Ubuntu server using SSH.
3. If you are using an EC2 instance, open the EC2 console and identify its public IP address or DNS name.
4. Confirm that the EC2 security group allows SSH from your trusted IP address.
5. Use the correct private key and default username for your image. For many Ubuntu EC2 images, the username is `ubuntu`.

Example:

```bash
ssh -i /path/to/your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

6. If the connection is successful, the terminal displays the remote machine prompt.
7. Confirm the current user and operating system:

```bash
whoami
cat /etc/os-release
```

**Screenshot 1 – SSH connection to Ubuntu machine**

Save your screenshot as:

`Day24_25_files/01-ssh-ubuntu.png`

## Step 2: Update the Package Index

1. Before installing software, update the package index.
2. Run:

```bash
sudo apt update
```

3. Wait for the command to finish.
4. If package updates are required, you may run:

```bash
sudo apt upgrade -y
```

5. Check that the command completes without repository or network errors.

**Screenshot 2 – Ubuntu package update**

`![Ubuntu package update](Day24_25_files/02-apt-update.png)`

## Step 3: Install Node.js and npm

Choose one installation method approved for your environment.

### Option A: Install from the Ubuntu repository

```bash
sudo apt install -y nodejs npm
```

This is the simplest method, but the version may not be the latest supported Node.js release.

### Option B: Install a current LTS release using NodeSource

If your organization permits NodeSource, follow its current official installation instructions for the required LTS release. The setup command changes over time, so use the current instructions from the official NodeSource documentation rather than an old copied command.

After installation, check the versions:

```bash
node --version
npm --version
```

6. Confirm that both commands return version numbers.
7. If the terminal reports `command not found`, review the installation output and PATH configuration.

**Screenshot 3 – Node.js and npm installation**

`![Node and npm installation](Day24_25_files/03-node-npm-install.png)`

## Step 4: Create a Project Directory

1. Create a directory for the Node.js practical.
2. Move into the directory.
3. Confirm the current working directory.

```bash
mkdir -p ~/day24-node-app
cd ~/day24-node-app
pwd
```

4. The `pwd` command should show the project directory.
5. Keep the source files for this practical inside this folder.

**Screenshot 4 – Node.js project directory**

`![Project directory](Day24_25_files/04-project-directory.png)`

## Step 5: Initialize the Node.js Project

1. Run the npm initialization command:

```bash
npm init -y
```

2. npm creates a `package.json` file in the project directory.
3. The `package.json` file stores project details, scripts, dependencies, and package metadata.
4. Display the file contents:

```bash
cat package.json
```

5. Review fields such as `name`, `version`, `description`, and `scripts`.

**Screenshot 5 – npm init and package.json**

`![Package JSON](Day24_25_files/05-package-json.png)`

## Step 6: Create a Basic Node.js Application

1. Create a file named `app.js`:

```bash
nano app.js
```

2. Enter the following code:

```javascript
const http = require("http");

const hostname = "0.0.0.0";
const port = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader("Content-Type", "text/plain");
  res.end("Hello from Node.js application!\n");
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

3. Save the file and exit the editor.
4. The application creates a simple HTTP server.
5. It listens on port `3000` unless another port is supplied through the `PORT` environment variable.
6. When a request reaches the server, it responds with a short message.

**Screenshot 6 – Node.js application source code**

`![Node application code](Day24_25_files/06-app-code.png)`

## Step 7: Run the Node.js Application

1. From the project directory, run:

```bash
node app.js
```

2. The terminal should display a message that the server is running.
3. Keep this terminal session open while testing the application.
4. Open a second terminal session and connect to the same machine, or use a local request from the same machine.
5. Test the application with:

```bash
curl http://127.0.0.1:3000
```

6. The expected response is:

```text
Hello from Node.js application!
```

7. If you want to access the app from another machine, configure the appropriate inbound network rule for port `3000` only from a trusted source. Do not expose development services publicly without a security requirement.
8. Stop the application with `Ctrl + C` when testing is complete.

**Screenshot 7 – Node.js server running**

`![Node server running](Day24_25_files/07-node-server-running.png)`

## Step 8: Verify the Application Response

1. Run the `curl` command again while the server is running.
2. Confirm that the expected message is returned.
3. If the request fails, verify that the Node process is still running and that the request uses the correct port.
4. Check whether another process is already using port `3000`.

Useful command:

```bash
ss -ltnp | grep 3000
```

**Screenshot 8 – Successful Node.js response**

`![Node response](Day24_25_files/08-node-response.png)`

---

# Practical Implementation – Day 25: Nexus Repository Manager

## Prerequisites

- Nexus Repository Manager is installed and running, or you have access to an existing Nexus server.
- You know the Nexus server URL and port provided by your instructor or administrator.
- Your account has permission to browse repositories and, for the publishing section, permission to create or upload npm packages.
- Node.js and npm are installed on the machine used for the practical.

> **Important:** Nexus screens and menu names vary between versions. Repository creation may require an administrator account. Do not use an administrator account for normal package publishing if a limited-purpose account can be created.

## Step 9: Open Nexus Repository Manager

1. Open a web browser.
2. Enter the Nexus Repository Manager URL supplied for your environment.
3. A common default URL format is:

```text
http://<NEXUS-SERVER-IP>:8081
```

4. Replace the placeholder with the actual server IP address or DNS name.
5. Press Enter to open the Nexus login page.
6. Sign in using the credentials supplied by your administrator or created during installation.
7. After successful login, the Nexus dashboard is displayed.
8. Locate the navigation options for repositories and administration.

**Screenshot 9 – Nexus Repository Manager dashboard**

`![Nexus dashboard](Day24_25_files/09-nexus-dashboard.png)`

## Step 10: Open the Repository List

1. From the Nexus navigation panel, open **Browse** to view available repositories.
2. If you have administrative permission and need to create repositories, open **Server administration and configuration** and then **Repositories**.
3. Review the repositories already configured.
4. Identify the repository formats and names.
5. For this practical, you need an npm hosted repository for publishing and an npm proxy or group repository for package consumption.

**Screenshot 10 – Nexus repository list**

`![Nexus repositories](Day24_25_files/10-nexus-repository-list.png)`

## Step 11: Create an npm Hosted Repository

1. Open **Repositories** in the Nexus administration area.
2. Click **Create repository**.
3. Select the **npm (hosted)** recipe.
4. Enter a clear repository name, for example:

```text
npm-hosted
```

5. Review the deployment policy. For a learning practical, use the policy approved by your instructor. A policy that permits redeployment may be convenient for repeated practice, but production repositories commonly use immutable release versions.
6. Review the remaining settings and keep the approved defaults unless your environment requires changes.
7. Click **Create repository**.
8. Confirm that `npm-hosted` appears in the repository list.

**Screenshot 11 – npm hosted repository creation**

`![npm hosted setup](Day24_25_files/11-npm-hosted-create.png)`

## Step 12: Create or Identify an npm Proxy Repository

1. In the repository administration page, click **Create repository** if a proxy repository does not already exist.
2. Select **npm (proxy)**.
3. Enter a repository name, for example:

```text
npm-proxy
```

4. Set the remote storage URL to the public npm registry:

```text
https://registry.npmjs.org
```

5. Review the cache and negative-cache settings. Keep the defaults unless your administrator has provided different values.
6. Click **Create repository**.
7. If an npm proxy repository already exists, note its name and URL instead of creating a duplicate.

**Screenshot 12 – npm proxy repository**

`![npm proxy repository](Day24_25_files/12-npm-proxy.png)`

## Step 13: Create or Identify an npm Group Repository

1. Open the repository creation page.
2. Select **npm (group)** if your environment requires a combined npm endpoint.
3. Enter a name such as:

```text
npm-group
```

4. Add the npm hosted and npm proxy repositories as group members.
5. Arrange the members according to the repository policy provided by your administrator.
6. Save the group repository.
7. If a group repository already exists, use its URL rather than creating another one.

A group repository can provide one endpoint for downloading packages from both the internal hosted repository and the remote proxy repository.

**Screenshot 13 – npm group repository configuration**

`![npm group repository](Day24_25_files/13-npm-group.png)`

## Step 14: Copy the npm Repository URLs

1. Return to the Nexus repository list.
2. Open the details for the npm hosted repository.
3. Copy its URL. This URL is used to publish the package.
4. Open the npm group repository details and copy its URL. This URL can be used to install packages.
5. Keep the URLs available for the npm configuration steps.
6. Use the exact URLs displayed by your Nexus server. Do not assume that every Nexus installation uses the same path or port.

Example URL patterns (replace these with your actual Nexus URLs):

```text
Hosted: http://<NEXUS-SERVER-IP>:8081/repository/npm-hosted/
Group:  http://<NEXUS-SERVER-IP>:8081/repository/npm-group/
```

**Screenshot 14 – Hosted and group repository URLs**

`![Nexus npm URLs](Day24_25_files/14-npm-repository-urls.png)`

## Step 15: Configure npm to Use Nexus for Package Downloads

1. Return to the Ubuntu terminal.
2. Move to your Node.js project directory:

```bash
cd ~/day24-node-app
```

3. Configure npm to use the Nexus group repository URL. Replace the URL with the actual group URL copied from Nexus:

```bash
npm config set registry http://<NEXUS-SERVER-IP>:8081/repository/npm-group/
```

4. Verify the configured registry:

```bash
npm config get registry
```

5. The output should show your Nexus group repository URL.
6. Test access to the registry:

```bash
npm ping
```

7. If authentication is required, configure an npm access token or credentials using the method supported by your Nexus version and organization. Avoid putting passwords directly in command history or committing credential files to Git.
8. If your Nexus server uses HTTPS with a trusted certificate, use the HTTPS repository URL.

**Screenshot 15 – npm registry configured to Nexus**

`![npm registry configuration](Day24_25_files/15-npm-registry-config.png)`

## Step 16: Install a Package Through Nexus

1. Make sure the npm registry is set to the Nexus group repository.
2. Install a small public package for testing. For example:

```bash
npm install is-number
```

3. npm requests the package from the configured Nexus group repository.
4. Nexus serves the package from its hosted/proxy configuration. If it is not already cached, the proxy can retrieve it from the remote npm registry.
5. After installation, inspect the project files:

```bash
ls
cat package.json
```

6. The package should appear in the dependencies section of `package.json`, and npm should create or update `package-lock.json`.
7. If installation fails, check the repository URL, network access, repository status, and authentication settings.

**Screenshot 16 – npm package installed through Nexus**

`![Package install through Nexus](Day24_25_files/16-npm-package-install.png)`

## Step 17: Prepare a Package for Publishing

1. Create a simple package folder:

```bash
mkdir -p ~/day25-npm-package
cd ~/day25-npm-package
```

2. Initialize the package:

```bash
npm init -y
```

3. Open `package.json`:

```bash
nano package.json
```

4. Update the package metadata. Use a unique package name that is not already present in your Nexus repository. For example:

```json
{
  "name": "radhika-day25-demo-package",
  "version": "1.0.0",
  "description": "Sample npm package for Nexus practical",
  "main": "index.js",
  "scripts": {
    "test": "node index.js"
  },
  "author": "Giddalur Radhika",
  "license": "ISC"
}
```

5. Save the file.
6. Create `index.js`:

```bash
nano index.js
```

7. Add a simple function:

```javascript
function greet(name) {
  return `Hello, ${name}! Welcome to the Node and Nexus practical.`;
}

console.log(greet("Radhika"));

module.exports = greet;
```

8. Save the file.
9. Run the package locally:

```bash
node index.js
```

10. Confirm that the greeting message is displayed.

**Screenshot 17 – Sample npm package files**

`![Sample npm package](Day24_25_files/17-npm-package-files.png)`

## Step 18: Configure npm Authentication for Nexus

1. Confirm the npm hosted repository URL.
2. Use a Nexus user account that has permission to publish to the npm hosted repository.
3. Sign in using the npm authentication method supported by your Nexus version. The exact command and token workflow can differ between Nexus versions and security configurations.
4. If your administrator has provided an npm-compatible login workflow, use that workflow with the hosted repository URL.
5. Do not paste a real password or access token into this README, a screenshot, a public repository, or a shared terminal recording.
6. If npm creates a local `.npmrc` file containing credentials, ensure it is excluded from Git.

Example `.gitignore` entries:

```gitignore
node_modules/
.npmrc
.env
```

7. Confirm that authentication succeeds before attempting to publish.

**Screenshot 18 – npm authentication with Nexus**

`![Nexus npm authentication](Day24_25_files/18-npm-authentication.png)`

## Step 19: Publish the npm Package to Nexus

1. Move to the package directory:

```bash
cd ~/day25-npm-package
```

2. Confirm the package name and version:

```bash
npm pkg get name version
```

3. Publish to the Nexus npm hosted repository. Replace the URL with the exact hosted repository URL:

```bash
npm publish --registry=http://<NEXUS-SERVER-IP>:8081/repository/npm-hosted/
```

4. If your Nexus configuration requires a different authentication or publish workflow, follow the instructions for your Nexus version.
5. Wait for npm to report that the package was published.
6. If publishing fails, check the package name, version, credentials, deployment policy, and user permissions.
7. npm package versions are normally immutable in release repositories. If you need to publish an updated package, increase the version in `package.json` before publishing again.

**Screenshot 19 – npm publish command and success output**

`![npm publish](Day24_25_files/19-npm-publish.png)`

## Step 20: Verify the Package in Nexus

1. Open the Nexus Repository Manager in your browser.
2. Select **Browse**.
3. Open the npm hosted repository.
4. Search for the package name used in `package.json`.
5. Open the package entry and verify that the expected version is present.
6. Confirm that the uploaded package metadata and files are visible.
7. This confirms that the package was published to the Nexus hosted repository.

**Screenshot 20 – Published npm package in Nexus**

`![Published package in Nexus](Day24_25_files/20-package-in-nexus.png)`

## Step 21: Verify Package Installation from Nexus

1. Create a separate test directory:

```bash
mkdir -p ~/day25-install-test
cd ~/day25-install-test
npm init -y
```

2. Install the package from the Nexus hosted repository:

```bash
npm install radhika-day25-demo-package \
  --registry=http://<NEXUS-SERVER-IP>:8081/repository/npm-hosted/
```

3. Replace the package name and URL with the actual values used in your practical.
4. Confirm that npm reports a successful installation.
5. List the installed dependency:

```bash
npm list --depth=0
```

6. This verifies that the package can be retrieved from Nexus.

**Screenshot 21 – Package installed from Nexus**

`![Package installed from Nexus](Day24_25_files/21-package-install-from-nexus.png)`

---

## Verification Checklist

### Day 24 – Node.js

- [ ] Connected to the Ubuntu machine using SSH.
- [ ] Updated the package index.
- [ ] Installed Node.js and npm.
- [ ] Verified Node.js and npm versions.
- [ ] Created a Node.js project directory.
- [ ] Initialized the project using `npm init`.
- [ ] Created the `app.js` application.
- [ ] Started the Node.js server.
- [ ] Tested the server response successfully.

### Day 25 – Nexus Repository Manager

- [ ] Opened and signed in to Nexus Repository Manager.
- [ ] Reviewed the repository list.
- [ ] Created or identified an npm hosted repository.
- [ ] Created or identified an npm proxy repository.
- [ ] Created or identified an npm group repository.
- [ ] Copied the correct repository URLs.
- [ ] Configured npm to use the Nexus group repository.
- [ ] Installed a package through Nexus.
- [ ] Created a sample npm package.
- [ ] Configured authentication securely.
- [ ] Published the package to the npm hosted repository.
- [ ] Verified the package in Nexus.
- [ ] Installed the published package from Nexus.

## Security Best Practices

- Use SSH keys and restrict SSH access to trusted IP addresses.
- Use HTTPS for Nexus wherever possible.
- Create separate Nexus accounts with only the permissions required for each task.
- Do not use administrator credentials for routine package publishing.
- Never commit `.npmrc`, access tokens, passwords, or private keys to a Git repository.
- Add `node_modules/`, `.env`, and local credential files to `.gitignore`.
- Avoid exposing development ports publicly.
- Keep Node.js, npm, Nexus, and their dependencies updated according to organizational policy.
- Review repository permissions and deployment policies before publishing packages.

## Common Troubleshooting

| Problem | Possible reason | What to check |
|---|---|---|
| `node: command not found` | Node.js is not installed or is not in PATH | Recheck installation and run `which node` |
| `npm: command not found` | npm is missing or PATH is incorrect | Reinstall or configure npm according to the selected Node.js installation method |
| Node app cannot start | Port is already in use or code has an error | Check terminal output and run `ss -ltnp` |
| `npm ping` fails | Incorrect Nexus URL, network issue, or authentication | Check the repository URL, Nexus status, and access permissions |
| npm install returns 404 | Package is not available through the selected repository | Check proxy/group membership and package name |
| npm publish returns 401/403 | Authentication failed or user lacks deployment permission | Check credentials and Nexus privileges |
| npm publish rejects the version | That package version already exists or redeployment is blocked | Increase the package version and publish again |

## Conclusion

In Day 24, Node.js and npm were installed and verified on an Ubuntu machine. A basic Node.js HTTP application was created, executed, and tested to understand how JavaScript can run outside a browser.

In Day 25, Nexus Repository Manager was explored and configured for npm package management. Hosted, proxy, and group repository concepts were covered. npm was configured to communicate with Nexus, a sample package was published to the hosted repository, and the package was verified and installed. These practicals demonstrate how Node.js development can be combined with centralized artifact management in a DevSecOps workflow.

---

## Practical Screenshot Folder

Add your own practical screenshots manually to the `Day24_25_files` folder. The image paths in this README are placeholders. Use the filenames below, or change the image links in the README to match your own filenames.

```text
day-24-25-node-nexus/
├── README.md
└── Day24_25_files/
    ├── 01-ssh-ubuntu.png
    ├── 02-apt-update.png
    ├── 03-node-npm-install.png
    ├── 04-project-directory.png
    ├── 05-package-json.png
    ├── 06-app-code.png
    ├── 07-node-server-running.png
    ├── 08-node-response.png
    ├── 09-nexus-dashboard.png
    ├── 10-nexus-repository-list.png
    ├── 11-npm-hosted-create.png
    ├── 12-npm-proxy.png
    ├── 13-npm-group.png
    ├── 14-npm-repository-urls.png
    ├── 15-npm-registry-config.png
    ├── 16-npm-package-install.png
    ├── 17-npm-package-files.png
    ├── 18-npm-authentication.png
    ├── 19-npm-publish.png
    ├── 20-package-in-nexus.png
    └── 21-package-install-from-nexus.png
```

*Screenshots are not included in this ZIP. Add your own screenshots after extracting the folder.*
