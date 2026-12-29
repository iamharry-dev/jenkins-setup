# Maven Installation and Configuration

## 1. Maven Installation

Install Apache Maven on Amazon Linux EC2.

### Step 1: Install Maven Package

```bash
sudo yum install maven -y
```

### Step 2: Verify Maven Installation

```bash
mvn -version
```
If Maven version details appear, installation is successful.

This command displays:
- Apache Maven version
- Java version
- Maven home directory
- Java home directory

### Step 3: Environment Variables

- No need to set environment variables manually.
- Maven can be used directly after installation.
- Package installation configures the required executable path.

## Installation Summary

| Details | Value |
|---|---|
| Package | `maven` |
| Installation | `sudo yum install maven -y` |
| Verify | `mvn -version` |
| Environment variables | No manual configuration required |
| Purpose | Java application build automation |

**Status: Maven installation completed successfully.**

## 4. Maven Build Lifecycle Commands

| Command | Description |
|---|---|
| `mvn clean` | Removes previous build output (target directory). |
| `mvn compile` | Compiles Java source files. |
| `mvn test` | Runs unit tests. |
| `mvn package` | Packages compiled code into JAR/WAR (stored in target/). |
| `mvn install` | Packages and installs the artifact into the local Maven repository. |
| `mvn deploy` | Sends the packaged artifact to a remote repository (e.g., Nexus). |
| `mvn clean install` | Cleans, compiles, tests, packages, and installs in one command. |

### Important Notes

- `clean` belongs to Maven's clean lifecycle.
- `compile`, `test`, `package`, `install`, and `deploy` belong to Maven's default lifecycle.

**Real-Time Jenkins Pipeline Command:**

```bash
mvn clean package
```

This command is commonly used in Jenkins CI pipelines to clean old output, compile code, run tests, and generate a JAR/WAR.
