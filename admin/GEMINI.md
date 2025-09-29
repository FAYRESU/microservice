# Gemini Project Context: Spring Boot Admin Server

## Project Overview

This project is a **Spring Boot Admin Server** application, built and managed with **Apache Maven**. Its primary purpose is to provide a web interface for monitoring and managing other Spring Boot microservices within an environment.

- **Core Technology:** Java 21, Spring Boot 3.5.0
- **Key Dependency:** `spring-boot-admin-starter-server`
- **Build System:** Apache Maven
- **Configuration:** The application is configured to run on port `8282`, as specified in `src/main/resources/application.properties`.

The main application entry point is the `AdminApplication` class, which is annotated with `@EnableAdminServer` to activate the admin server functionality.

## Building and Running

This project uses the Maven Wrapper (`mvnw`), so a local Maven installation is not required.

### Build

To compile the project and package it into a JAR file, run the following command from the project root:

```bash
./mvnw clean install
```

On Windows, use:

```bash
mvnw.cmd clean install
```

### Run

To start the application, use the Spring Boot Maven plugin:

```bash
./mvnw spring-boot:run
```

Alternatively, after building the project, you can run the packaged JAR file directly:

```bash
java -jar target/admin-0.0.1-SNAPSHOT.jar
```

Once started, the Spring Boot Admin UI will be accessible at [http://localhost:8282](http://localhost:8282).

### Test

To run the test suite, execute:

```bash
./mvnw test
```

## Development Conventions

The project follows the standard directory structure for a Maven project.

- **Source Code:** `src/main/java`
- **Resources:** `src/main/resources`
- **Tests:** `src/test/java`

Any new Java classes should be created within the `com.example.admin` package or its sub-packages. Configuration properties should be added to the `application.properties` file.
