# Day 8 — Spring Boot Application Deployment on EC2

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 9 December 2026  
**Topic:** Spring Boot Deployment  

> **Goal:** Understand application deployment, configure a Java environment on AWS EC2, and run a basic Spring Boot application in the cloud.

## By the end of this day, I learned

- Understand application deployment.
- Understand Java, Spring Boot, Maven, JAR files, and EC2.
- Configure an EC2 instance for a Java application.
- Understand application ports and security-group inbound rules.
- Transfer and run a Spring Boot application on EC2.
- Test the deployed application and inspect basic logs.

## Focus :-

**Spring Boot · Java · EC2 · Maven · JAR · Application ports · Security groups · Deployment**

---

## 1. What is application deployment?

Application deployment is the process of making an application available in an environment where users or other systems can access it.

During development, an application may run on a developer's computer. Deployment moves it to a server or cloud environment so it can run there.

In this practical, the target server is an **Amazon EC2 instance** and the application is a **Spring Boot Java application**.

### Important terms

| Term | Meaning |
|---|---|
| Java | Programming language and runtime platform used by the application |
| Spring Boot | Java framework that simplifies building stand-alone Spring applications |
| Maven | Build and dependency-management tool |
| JAR | Java archive; Spring Boot can package an executable application JAR |
| EC2 | AWS service that provides virtual servers called instances |
| Port | Number used by a network service to receive traffic |
| Security group | Virtual firewall controlling traffic to and from an EC2 instance |
| SSH | Secure remote terminal connection |
| SCP | Secure file copy over SSH |

## 2. Deployment workflow

![Spring Boot deployment workflow](images/deployment-flow.png)

1. Prepare the Spring Boot source project.
2. Build the project and generate an executable JAR.
3. Launch and configure an EC2 instance.
4. Install a Java runtime compatible with the project.
5. Transfer the JAR to EC2.
6. Start the application.
7. Allow the required application port through the security group.
8. Test the application endpoint.

## 3. Understand the Spring Boot project

A typical Maven project looks like this:

```text
spring-boot-demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── .../Application.java
│   │   └── resources/
│   │       └── application.properties
├── pom.xml
└── mvnw
```

- `pom.xml`: project details, dependencies, and build configuration.
- `src/main/java`: Java source code.
- `src/main/resources`: application configuration and resources.
- `application.properties`: settings such as the server port.
- `mvnw`: Maven Wrapper script, if included.

A Spring Boot entry point commonly looks like:

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

A simple controller example:

```java
@RestController
public class HelloController {
    @GetMapping("/")
    public String home() {
        return "Spring Boot application is running!";
    }
}
```

These are illustrative examples. Your trainer's project may use different class names, endpoints, or code.

## 4. Understand application ports

Spring Boot commonly uses port `8080` by default. You can set it explicitly in `src/main/resources/application.properties`:

```properties
server.port=8080
```

A port identifies the network endpoint on which the application listens. The port in the application configuration must match the port allowed by the EC2 security group and used in the browser URL.

Opening a security-group port does not start an application. The application must also be running and listening on that port.

## 5. Build the Spring Boot application

Open Terminal on your computer and move into the project directory:

```bash
cd path/to/spring-boot-demo
```

Check installed versions:

```bash
java -version
mvn -version
```

If the project contains Maven Wrapper:

```bash
./mvnw clean package
```

Otherwise:

```bash
mvn clean package
```

Meaning:
- `clean` removes previous build output.
- `package` compiles, runs configured tests, and packages the project.

The generated JAR is normally inside `target/`:

```bash
ls -lh target/*.jar
```

Use the actual JAR filename in later commands.

### Optional: test locally

```bash
java -jar target/<your-application-name>.jar
```

Open `http://localhost:8080/` in your browser. Use the endpoint implemented by your project. Stop the app with `Ctrl + C`.

## 6. Launch an EC2 instance

In the AWS Management Console:

1. Open **EC2** and select **Instances**.
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 11 20 44 PM" src="https://github.com/user-attachments/assets/29d300ed-d3d1-4d37-a539-34189f05205b" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 17 38 PM" src="https://github.com/user-attachments/assets/18fec93c-5c99-4b29-8135-8636fe2f7f44" />


2. Choose **Launch instances**.
3. Enter a name such as `spring-boot-demo`.
4. Select the operating system image used in your practical. The commands in this guide assume **Ubuntu Server**.
5. Select an instance type appropriate for a learning/demo workload and your account.
6. Create or select a key pair. Download and securely store the private key.
7. Configure the network and security group.
8. Launch the instance.
9. Wait until the instance is running and its status checks have passed.

### Security-group inbound rules

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | My IP | Remote terminal access |
| Custom TCP | 8080 | Your known IP, where practical | Access the demo application |

For a temporary class demonstration, a trainer may ask for broader access to port `8080`. Only use the required access and remove the rule when finished.

**Security reminders:**
- Restrict SSH (`22`) to your IP where possible; avoid exposing it to everyone.
- Never upload your `.pem` private key to GitHub.
- Do not put AWS access keys, passwords, or secrets in source code or screenshots.
- For production, use HTTPS through an appropriate reverse proxy or load balancer.

## 7. Connect to EC2 using SSH
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 55 08 PM" src="https://github.com/user-attachments/assets/a9e45449-501f-453f-bf15-341dad103cad" />

On your Mac/Linux terminal, move to the directory containing your downloaded key:

```bash
cd ~/Downloads
```

Restrict key-file permissions:

```bash
chmod 400 <your-key-file>.pem
```

Connect to an Ubuntu instance:

```bash
ssh -i <your-key-file>.pem ubuntu@<EC2-PUBLIC-IP>
```

Replace the placeholders with your actual key filename and EC2 public IPv4 address. Ubuntu commonly uses `ubuntu` as the SSH username; other AMIs may use a different username.

## 8. Install or verify Java on EC2
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 55 14 PM" src="https://github.com/user-attachments/assets/f9935ddc-adba-4eb6-932d-5b02f31084a3" />

The following commands are for Ubuntu. First update package information:

```bash
sudo apt update
```

Check whether Java is already installed:

```bash
java -version
```

If Java is missing, install the version required by your Spring Boot project. For example, for a project requiring Java 17:

```bash
sudo apt install -y openjdk-17-jre
```

Verify:

```bash
java -version
```

The runtime on EC2 must be compatible with the Java version used by the project. If your trainer used Amazon Linux, use its package-manager commands instead of Ubuntu's `apt` commands.

## 9. Transfer the JAR to EC2 using SCP
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 55 20 PM" src="https://github.com/user-attachments/assets/3068d4b0-a1f1-42c9-9ba5-96bbc39a9661" />

Open a **new local terminal window** on your computer. Run the copy command from the location of your key file:

```bash
scp -i <your-key-file>.pem \
  path/to/target/<your-application-name>.jar \
  ubuntu@<EC2-PUBLIC-IP>:/home/ubuntu/
```

This copies the JAR from your computer to the Ubuntu user's home directory on EC2.

On the EC2 terminal, verify that it arrived:

```bash
ls -lh ~/*.jar
```

## 10. Run the Spring Boot application

<img width="1470" height="956" alt="Screenshot 2026-12-17 at 1 52 56 PM" src="https://github.com/user-attachments/assets/ca9ac70e-3f9c-4099-9712-1ba36b79c00a" />

<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 43 28 PM" src="https://github.com/user-attachments/assets/8f40cffd-c35b-4a07-8748-d7b746f143bf" />

On the EC2 terminal:

```bash
java -jar ~/<your-application-name>.jar
```

Replace the placeholder with the real JAR filename. Check the startup output for a message indicating that the embedded web server started and is listening on the configured port.

Keep the terminal session open while testing. The application stops when its process is stopped or ends.

### Optional: run in the background for a temporary demo

```bash
nohup java -jar ~/<your-application-name>.jar > app.log 2>&1 &
```

View logs:

```bash
tail -f app.log
```

Stop viewing logs with `Ctrl + C`; this does not necessarily stop the application.

Find the Java process:

```bash
ps -ef | grep '[j]ava'
```

Stop the correct application process using its PID:

```bash
kill <PID>
```

Do not terminate an unrelated Java process. For production services, use a managed service such as `systemd` rather than relying on `nohup`.

## 11. Test the deployed application

<img width="1455" height="455" alt="image" src="https://github.com/user-attachments/assets/fdd02ccf-bc5a-4b83-b996-658d5e54a198" />

<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 55 25 PM" src="https://github.com/user-attachments/assets/63830ef3-acbc-4146-8948-88322c933c17" />

<img width="1220" height="793" alt="image" src="https://github.com/user-attachments/assets/f4062019-3816-4a83-9fbd-7ac308c5bf18" />

From your local browser, open:

```text
http://<EC2-PUBLIC-IP>:8080/
```

Replace the IP, port, and endpoint path with the values used by your instance and application.

A successful response should show the message or page returned by your Spring Boot application.

### Troubleshooting checklist

If the application does not open, check:

1. Is the EC2 instance running?
2. Can you connect through SSH?
3. Is a compatible Java runtime installed?
4. Did the JAR start without errors?
5. Is the application listening on the expected port?
6. Does the security group allow inbound traffic on that port from your source?
7. Are you using the correct public IP and endpoint?
8. Is the application bound to an externally reachable interface?

Useful commands:

```bash
java -version
ps -ef | grep '[j]ava'
sudo ss -lntp
```

For a background process:

```bash
tail -n 100 app.log
```

## 12. Important commands for revision

### On your local computer

```bash
java -version
mvn -version
./mvnw clean package
ls -lh target/*.jar
chmod 400 <your-key-file>.pem
ssh -i <your-key-file>.pem ubuntu@<EC2-PUBLIC-IP>
scp -i <your-key-file>.pem target/<your-application-name>.jar ubuntu@<EC2-PUBLIC-IP>:/home/ubuntu/
```

### On Ubuntu EC2

```bash
sudo apt update
java -version
sudo apt install -y openjdk-17-jre
java -jar ~/<your-application-name>.jar
```

Install Java only if missing, and choose the version required by the project.

## 13. Short recap:-

**1. What is application deployment?**  
Making an application available in a target environment for users or other systems.

**2. What is Spring Boot?**  
A Java framework that simplifies the development of stand-alone Spring applications.

**3. What is EC2?**  
An AWS service that provides virtual computing servers.

**4. What is a JAR file?**  
A Java archive used to package Java classes and resources. An executable Spring Boot JAR can package application dependencies too.

**5. What is Maven?**  
A build automation and dependency-management tool used in Java projects.

**6. What does `mvn clean package` do?**  
It cleans previous build output and builds/packages the project.

**7. What does `java -jar` do?**  
It runs an executable JAR using the Java runtime.

**8. What is port 8080?**  
A commonly used default HTTP application port for Spring Boot.

**9. What is a security group?**  
A virtual firewall that controls network traffic to and from AWS resources such as EC2 instances.

**10. What is SSH?**  
A secure protocol for accessing a remote system through a terminal.

**11. What is SCP?**  
A command-line method for securely copying files over SSH.

**12. Why must the security group allow the application port?**  
The inbound rule permits network traffic to reach the application port from the configured source.

**13. Why is Java needed on EC2?**  
The Java runtime executes the Spring Boot JAR.

**14. What is the difference between local execution and cloud deployment?**  
Local execution runs on a developer's computer; cloud deployment runs on a cloud-hosted server such as EC2.

**15. How can application logs be checked?**  
Read terminal output or use a command such as `tail -f app.log` when output is redirected to a file.

## 14. Practical steps — 



| Screenshot | Suggested filename |
|---|---|
| Spring Boot project structure | `01-project-structure.png` |
| Java and Maven versions | `02-java-maven-version.png` |
| Maven build successful | `03-maven-build.png` |
| EC2 instance running | `04-ec2-instance.png` |
| Security-group inbound rules | `05-security-group.png` |
| SSH connection | `06-ssh-connection.png` |
| Java on EC2 | `07-java-on-ec2.png` |
| JAR transfer | `08-jar-transfer.png` |
| Application running | `09-application-running.png` |
| Browser test | `10-browser-test.png` |

After adding a screenshot, include it in this README. Example:

```markdown
### 1. Spring Boot project structure

![Spring Boot project structure](screenshots/01-project-structure.png)
```

Repeat for each screenshot you actually capture. Do not add screenshots that you did not take.

## 15. Practice checklist

- [ ] Understand application deployment.
- [ ] Identify the Spring Boot project files.
- [ ] Check Java and Maven versions.
- [ ] Build the project and generate the JAR.
- [ ] Launch an EC2 instance.
- [ ] Configure the security group.
- [ ] Connect using SSH.
- [ ] Install or verify a compatible Java runtime.
- [ ] Transfer the JAR using SCP.
- [ ] Run the application using `java -jar`.
- [ ] Test using the EC2 public IP and application port.
- [ ] Inspect logs and troubleshoot.
- [ ] Stop the application and remove temporary access rules/resources when the practical is complete.

## 16. Final learning summary

On Day 8, I learned the basic process of deploying a Java Spring Boot application on an AWS EC2 instance. I understood how a Spring Boot project is packaged into an executable JAR, how to prepare an EC2 environment with a compatible Java runtime, how to transfer the JAR using SCP, and how to run and test the application through its configured port. I also learned the importance of EC2 security-group rules, SSH access, and application logs.

**Day 8 complete — Spring Boot Application Deployment on EC2**


