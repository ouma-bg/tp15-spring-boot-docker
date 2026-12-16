# Dockerized Spring Boot API

Academic lab: packaging and running a Spring Boot REST API with Docker and Docker Compose.

## What this project demonstrates

DockerDemoController exposes /api/hello and /health. The Dockerfile copies a prebuilt JAR from target/, so package the application before building the container. No database service is required.

## Technology

- Java 17 and Maven
- `spring-boot-starter-web`
- `spring-boot-starter-test`

## Repository layout

| Path | Purpose |
| --- | --- |
| [tp15-spring-boot-docker-main/pom.xml](tp15-spring-boot-docker-main/pom.xml) | Build and dependency definitions |
| [tp15-spring-boot-docker-main/src/main/java/](tp15-spring-boot-docker-main/src/main/java/) | Application source |
| [tp15-spring-boot-docker-main/src/main/resources/application-docker.properties](tp15-spring-boot-docker-main/src/main/resources/application-docker.properties) | Runtime configuration |
| [tp15-spring-boot-docker-main/src/main/resources/application.properties](tp15-spring-boot-docker-main/src/main/resources/application.properties) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
cd tp15-spring-boot-docker-main
mvn clean package -DskipTests
mvn spring-boot:run
```

## Verification

Run `mvn test` from `tp15-spring-boot-docker-main`. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.

## Module documentation

The [original module guide](tp15-spring-boot-docker-main/README.md) contains additional endpoints and configuration examples. Run its commands from the module directory shown above.

## Containers

From the module directory, run `mvn clean package`, then `docker compose up --build`. Stop with `docker compose down`.
