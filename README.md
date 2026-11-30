# JavaRunner

**JavaRunner** is a lightweight REST API service built with Spring Boot that allows clients to submit, compile, and execute Java code.

The application provides a simple HTTP interface for running Java programs and retrieving their output.

## Features

- **Code Execution** — submit Java source code and execute it through a REST API.
- **Default Code Template** — retrieve a ready-to-use Java `Main` class.
- **Temporary Execution Environment** — each execution uses a separate temporary directory.
- **Execution Timeout** — execution is intended to be limited to 10 seconds.
- **Output Handling** — capture program output and return it as an HTTP response.
- **Automatic Cleanup** — temporary execution files are deleted after execution.

## Tech Stack

- Java 17
- Spring Boot 4.1.2
- Spring Web MVC
- Maven
- Lombok

## Getting Started

### Prerequisites

Make sure you have installed:

- JDK 17 or later
- Git

### Clone the repository

```bash
git clone https://github.com/ixTager/JavaRunner.git
cd JavaRunner
```

### Run the application

Using Maven Wrapper:

**Linux / macOS**
```bash
./mvnw spring-boot:run
```

**Windows**
```cmd
mvnw.cmd spring-boot:run
```

By default, the application uses the port configured by Spring Boot (8080).

## API Reference

Base URL:

```text
http://localhost:8080/api/v1/code
```

### GET /api/v1/code

Returns a default Java code template.

**Example response:**

```java
class Main {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

### POST /api/v1/code

Submits Java source code for execution.

**Request body:**

```json
{
  "code": "class Main { public static void main(String[] args) { System.out.println(\"Hello JavaRunner!\"); } }"
}
```

**Example response:**

```text
Hello JavaRunner!
```

The response contains the captured program output as plain text.

## Project Structure

```text
JavaRunner/
├── src/
│   ├── main/
│   │   ├── java/com/ixtager/javarunner/
│   │   │   ├── controller/
│   │   │   │   └── CodeController.java
│   │   │   ├── request/
│   │   │   │   └── SendCodeRequest.java
│   │   │   ├── response/
│   │   │   │   └── CodeResponse.java
│   │   │   ├── service/
│   │   │   │   ├── CodeService.java
│   │   │   │   └── CodeServiceImpl.java
│   │   │   ├── util/
│   │   │   │   └── CodeUtil.java
│   │   │   └── JavaRunnerApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .mvn/
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## Configuration

The application uses `application.properties` for configuration.

```properties
spring.application.name=JavaRunner
sandbox.dir=src/main/java/com/ixtager/javarunner/sandBox
```

The `sandbox.dir` property specifies the directory where temporary execution environments are created.

## How It Works

1. The client sends Java source code to the REST API.
2. `CodeController` receives the request.
3. `CodeService` handles the execution process.
4. `CodeUtil` creates a temporary directory and writes the submitted source code to `Main.java`.
5. The Java runtime executes the source file.
6. Program output is collected and returned to the client.
7. Temporary files are removed after execution.

## Security Notice

JavaRunner currently executes submitted code as a local operating-system process. Temporary directories alone do not provide security isolation.

**Do not expose this service to untrusted users in production without additional sandboxing, resource limits, and process isolation.**

## License

No license has been specified yet.
