# Day 9 · Apache Maven

**Name:** Giddalur Radhika  
**Student ID:** STU-00059  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 10 December 2026  
**Topic:** Maven phases,lifecycle and packages

## By the end of this day

- Understand the standard Maven project structure.
- Explain what Maven does and why Java projects use it.
- Manage project dependencies through `pom.xml`.
- Understand software builds, Maven artifacts, and the local repository.
- Run common Maven commands and follow the main build lifecycle.
- Package a Java application as a JAR file.

## Topics covered

`pom.xml` · Dependencies · Build automation · Maven build lifecycle · Maven package · JAR files · Local repository · Artifacts

---

## 1. What is Apache Maven?

**Apache Maven** is a build automation and project management tool commonly used for Java projects. It helps developers manage dependencies, compile source code, run tests, package applications, and publish build outputs.

Maven uses a project configuration file named **`pom.xml`** (Project Object Model) to describe the project and its build settings.

In simple words: Maven automates many repetitive tasks that would otherwise have to be done manually.

## 2. Why do we use Maven?

Maven is useful because it:

- **Manages dependencies:** downloads and manages required libraries.
- **Automates builds:** compiles code, runs tests, and packages applications using commands.
- **Provides a standard structure:** makes Maven projects easier for developers to understand.
- **Handles versions:** lets us specify which version of a library the project needs.
- **Supports repeatable builds:** teammates and build servers can use the same project configuration.
- **Supports project distribution:** packages output such as JAR files and can publish artifacts to repositories.

Without a dependency manager, developers may need to download JAR files manually, add them to the project, and manage version conflicts themselves.

## 3. What does “build” mean in software development?

A **software build** is the process of turning source code and project resources into an output that can be tested, run, or distributed.

A typical Java build may:

1. Check the project configuration.
2. Compile `.java` source files into `.class` bytecode.
3. Run automated tests.
4. Package compiled classes and resources into a JAR or another distributable format.
5. Optionally install or publish the resulting artifact.

A build tool such as Maven runs these tasks in a consistent order.

## 4. Maven project structure

A standard Maven project commonly follows this layout:

```text
my-app/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/       # Application source code
    │   └── resources/  # Application resources/configuration
    └── test/
        ├── java/       # Test source code
        └── resources/  # Test resources
```

Important folders and files:

- `pom.xml` — project configuration, dependencies, plugins, and build settings.
- `src/main/java` — application Java source code.
- `src/main/resources` — files required by the application, such as configuration files.
- `src/test/java` — test source code.
- `src/test/resources` — resources used by tests.
- `target/` — generated build output. Maven creates this folder when building; it is normally not edited manually.

## 5. Understanding `pom.xml`

`pom.xml` is the central configuration file for a Maven project. It is written in XML.

A small example:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <dependencies>
        <!-- Add project dependencies here -->
    </dependencies>
</project>
```

Main elements:

- `modelVersion` — version of the POM model Maven understands.
- `groupId` — identifies the organization or project group, often written like a reversed domain name.
- `artifactId` — name of this project or module.
- `version` — version of the project.
- `packaging` — output type, commonly `jar` or `war`; if omitted, Maven defaults to `jar`.
- `dependencies` — external libraries required by the project.

## 6. What are dependencies?

A **dependency** is an external library or module that a project needs to compile, run, or test.

For example, a Java project may use a testing library. Instead of manually downloading its JAR file, we declare it in `pom.xml`. Maven resolves the library and its required transitive dependencies.

Example dependency declaration (illustrative version; use a version compatible with your project):

```xml
<dependencies>
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.13.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

Common dependency scopes:

- `compile` — available during compilation and at runtime; this is the default scope.
- `provided` — available for compilation and tests, but expected to be supplied by the runtime environment.
- `runtime` — not needed to compile the application, but needed at runtime.
- `test` — available only while compiling and running tests.

Maven can also download **transitive dependencies**: libraries required by dependencies that your project directly declares.

## 7. What are Maven artifacts?

An **artifact** is a file produced by a build or stored/distributed by Maven, such as a JAR or WAR file.

Maven identifies an artifact using coordinates:

- `groupId`
- `artifactId`
- `version`
- `packaging` (and, where applicable, a classifier)

For example, with:

```xml
<groupId>com.example</groupId>
<artifactId>my-app</artifactId>
<version>1.0.0</version>
<packaging>jar</packaging>
```

the usual packaged filename is:

```text
my-app-1.0.0.jar
```

Maven artifacts can be stored in repositories so that other projects or teams can use them.

## 8. Maven local repository

The **local repository** is a directory on your computer where Maven stores downloaded dependencies, plugins, and artifacts installed locally.

- Default location on Windows: `C:\Users\<username>\.m2\repository`
- Default location on Linux/macOS: `~/.m2/repository`

Maven checks the local repository before downloading a dependency from a remote repository. This avoids downloading the same files repeatedly.

To see Maven's effective settings and repository configuration, you can run:

```bash
mvn help:effective-settings
```

The default local repository can be changed in Maven's `settings.xml`.

**Remember:** the local repository is a cache/repository on your machine. It is not the same as your Git repository.

## 9. Maven lifecycle: the seven important steps

Maven has three built-in lifecycles: **default**, **clean**, and **site**. The default lifecycle contains more phases than the seven listed below. These are seven important phases commonly used to understand a Java build.

| Phase | What it does |
|---|---|
| `validate` | Checks that the project is correctly configured and the required information is available. |
| `compile` | Compiles the main application source code. |
| `test` | Compiles and runs unit tests using the configured test framework. |
| `package` | Packages compiled code and resources into the configured format, such as a JAR. |
| `verify` | Runs checks that help confirm the package meets quality or integration requirements. |
| `install` | Installs the built artifact into the local Maven repository so other local projects can use it. |
| `deploy` | Publishes the artifact to a remote repository for sharing with other developers or build systems. |

**Important:** These phases run in order. When you ask Maven to run a later phase, Maven also runs the earlier phases in that same lifecycle. For example, `mvn package` runs the phases leading up to `package`, not just the packaging task.

### Common Maven commands / four frequently used stages

If “Maven 4 phases” in the class refers to four frequently used commands/stages, these are often introduced first:

1. `mvn clean` — runs the separate clean lifecycle and removes the previous `target/` build output.
2. `mvn compile` — runs the default lifecycle through compilation.
3. `mvn test` — runs compilation and tests.
4. `mvn package` — runs the earlier default lifecycle phases and creates the package, such as a JAR.

Strictly speaking, `clean` is a phase in Maven's **clean lifecycle**, while `compile`, `test`, and `package` are phases in the **default lifecycle**. Maven does not have only four lifecycle phases.

Other useful commands:

```bash
mvn validate
mvn verify
mvn install
mvn deploy
mvn clean package
mvn -version
```

`mvn clean package` first removes old build output and then builds and packages the project.

## 10. Practical steps :-

The following is a repeatable practical workflow for a Maven Java project. Run the commands from the directory that contains `pom.xml`.
### Step 0 — Launch an Ec2 Instance and connect
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 17 52 PM" src="https://github.com/user-attachments/assets/c6850405-7043-4f79-962c-a049bb853b68" />
<img width="1470" height="956" alt="Screenshot 2026-12-14 at 9 17 38 PM" src="https://github.com/user-attachments/assets/47eda1cb-8a99-4ba1-8807-7c06886c3c6b" />

### Step 1 — Check Java and Maven
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 55 08 PM" src="https://github.com/user-attachments/assets/4f76736b-0a67-4e95-8257-70727603003f" />



```bash
java -version
mvn -version
```

**Explanation:** Confirms that Java and Maven are installed and available in the terminal. Maven also displays the Java version and Maven installation information it is using.

### Step 2 — Create or open a Maven project
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 55 14 PM" src="https://github.com/user-attachments/assets/c017c8d9-7a75-4c7b-91fb-427210f1dd9e" />



If creating a project manually, make the standard folders and add a `pom.xml` at the project root. If using an IDE or Maven archetype, choose a Maven project and check that the generated structure matches the standard layout.

**Explanation:** Maven expects the project configuration (`pom.xml`) at the project root and uses standard source and test folders by default.

### Step 3 — Add project details in `pom.xml`


Set the project's `groupId`, `artifactId`, `version`, and `packaging`.

**Explanation:** These values identify the project and help Maven name and manage the resulting artifact.

### Step 4 — Add a dependency

<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 55 20 PM" src="https://github.com/user-attachments/assets/2d02a8e1-0a71-4a2a-a6b7-46316e144a71" />


Add the required library inside the `<dependencies>` section of `pom.xml`.

**Explanation:** Maven reads the dependency coordinates and resolves the library and any transitive dependencies. The dependency is stored in the local repository when downloaded.

### Step 5 — Validate the project


```bash
mvn validate
```

**Explanation:** Runs the validation phase and checks that the project is sufficiently configured to proceed.

### Step 6 — Compile the source code
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 43 28 PM" src="https://github.com/user-attachments/assets/f0199244-b9f2-4d9e-a735-96b0beddb53c" />


```bash
mvn compile
```

**Explanation:** Maven compiles the main Java source files. Compiled `.class` files are normally written under `target/classes`.

### Step 7 — Run tests

```bash
mvn test
```

**Explanation:** Maven compiles test source files and runs tests configured for the project. Test reports are commonly written under `target/surefire-reports`.

### Step 8 — Package the application
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 7 55 25 PM" src="https://github.com/user-attachments/assets/af1a175b-62b8-4829-8fd1-388c8c1b4f1e" />
```bash
mvn package
```

**Explanation:** Maven runs the earlier required default lifecycle phases and creates the package. For a JAR project, look in the `target/` directory for a file such as `my-app-1.0.0.jar`.

### Step 9 — Verify the package
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 9 08 25 PM" src="https://github.com/user-attachments/assets/e447f42d-4b36-46c9-9035-7f29da167b9c" />
```bash
mvn verify
```

**Explanation:** Runs the lifecycle through the verification phase. Any configured verification checks are performed after packaging.

### Step 10 — Install the artifact locally
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 9 08 17 PM" src="https://github.com/user-attachments/assets/a09a89e9-7b11-45c5-a8c6-e996ef3f99cf" />

```bash
mvn install
```

**Explanation:** Builds the project through the install phase and copies the artifact and its POM into the local Maven repository. Another project on the same machine can then depend on it.

### Step 11 — Clean generated output
<img width="1470" height="956" alt="Screenshot 2026-12-11 at 9 08 10 PM" src="https://github.com/user-attachments/assets/bbb6d021-9d5d-4aa4-9495-bb53ed73519a" />
```bash
mvn clean
```

**Explanation:** Runs the clean lifecycle and removes generated build output, normally the `target/` directory. It does not delete source code or `pom.xml`.

### Step 12 — Check the generated JAR
<img width="1220" height="793" alt="image" src="https://github.com/user-attachments/assets/7be38998-b4f2-4bc9-8a3a-b6f8841de3b0" />
After running `mvn package` (or a later phase), inspect the `target/` directory.

```bash
# Windows Command Prompt
dir target

# Linux/macOS
ls target
```

**Explanation:** Confirms whether Maven generated the expected JAR. The exact filename depends on the project's `artifactId`, `version`, and packaging.

> If your trainer demonstrated `deploy`, remember that it publishes an artifact to a configured remote repository. It generally requires repository configuration and suitable credentials; it is not the same as pushing source code to GitHub.

## 11. What is a JAR file?

**JAR** stands for **Java Archive**. It is a package file used to bundle Java class files, resources, and metadata into one archive.

A Maven project with `jar` packaging usually creates its JAR inside `target/` when you run:

```bash
mvn package
```

A JAR is a build output. Whether it can be launched using `java -jar` depends on whether it has the required manifest entry and runtime dependencies available.

## 12. Maven and Git: what is the difference?

- **Maven** builds the Java project, manages dependencies, runs tests, and creates artifacts.
- **Git** tracks source-code changes and lets you commit and push them to a remote repository such as GitHub.

Usually, commit `pom.xml`, source code, tests, and README files. Do not normally commit the generated `target/` directory or your personal `.m2/` local repository.

Example `.gitignore` entries:

```gitignore
target/
*.class
```

## 13. Day 9 summary

- Apache Maven is a Java build automation and project management tool.
- `pom.xml` describes the project, its dependencies, and build configuration.
- Dependencies are external libraries used by a project.
- A software build transforms source code into testable or distributable output.
- Maven artifacts are identified by coordinates such as `groupId`, `artifactId`, and `version`.
- Maven's local repository stores downloaded dependencies and locally installed artifacts.
- The seven important default lifecycle phases covered here are `validate`, `compile`, `test`, `package`, `verify`, `install`, and `deploy`.
- `mvn package` creates the configured package, commonly a JAR.
- Maven builds the project; Git tracks and pushes the project source.

## Commands practised / reference

```bash
java -version
mvn -version
mvn validate
mvn compile
mvn test
mvn package
mvn verify
mvn install
mvn deploy
mvn clean
mvn clean package
```

---

**Day 9 completed — Apache Maven**  
*Topics: Maven basics, build automation, dependencies, `pom.xml`, lifecycle, local repository, artifacts, and JAR packaging.*
