# Copilot Instructions

## Project overview

This is a small Spring Boot application built with Maven and Java. It exposes REST endpoints, is packaged as an executable JAR, and is deployed by GitHub Actions to an EC2 host as a Docker container.

- Application package: `com.example.springbootgithubactionsdemo`
- Main class: `SpringbootGithubActionsDemoApplication`
- REST controllers: `src/main/java/com/example/springbootgithubactionsdemo/controller`
- Tests: `src/test/java`
- Configuration: `src/main/resources/application.properties`
- Build configuration: `pom.xml`
- Container configuration: `Dockerfile`
- Deployment workflow: `.github/workflows/deploy.yaml`

## Technology and conventions

- Use Java 25 and Spring Boot 4.1.2 conventions.
- Use Maven Wrapper commands (`./mvnw`) for project builds.
- Keep controller, service, repository, and configuration responsibilities in separate classes where appropriate.
- Follow existing Java package naming and REST controller patterns.
- Use constructor injection for dependencies.
- Keep endpoint paths consistent and use Spring HTTP annotations and `ResponseEntity` where appropriate.
- Prefer JUnit 5 and Spring Boot test annotations for tests.
- Do not add dependencies or framework migrations unless the task requires them.

## Build and test

Run the focused test suite while changing application code:

```bash
./mvnw test
```

Build the executable JAR:

```bash
./mvnw clean package
```

The CI workflow deliberately packages with tests skipped:

```bash
mvn clean package -DskipTests
```

Do not change test behavior or use `-DskipTests` as a substitute for running tests locally.

## Application configuration

- The application listens on port `8081`.
- Preserve `spring.application.name=springboot-github-actions-demo`.
- Treat environment-specific values and credentials as external configuration; do not commit secrets.
- Update configuration examples and documentation when adding configurable properties.

## Docker and deployment

- The Docker image runs the JAR as the container entrypoint.
- Preserve the `8081` container port unless deployment configuration is intentionally changed.
- GitHub Actions builds an `linux/arm64` image.
- The deployment workflow pulls the image, replaces the `spring-boot-app` container, and exposes it on host port `8081`.
- Never write Docker credentials, EC2 credentials, SSH private keys, or hosts into source files.
- GitHub Actions secrets used by `.github/workflows/deploy.yaml` are:
  - `DOCKER_USERNAME`
  - `DOCKER_PASSWORD`
  - `EC2_SSH_KEY`
  - `EC2_HOST`
  - `EC2_USER`

When changing Docker or deployment behavior, verify that the JAR is built before Docker builds and keep Java/runtime versions compatible across `pom.xml`, `Dockerfile`, and the workflow.

## Change guidance

- Make the smallest complete change for the requested behavior.
- Update or add tests for behavior changes.
- Run the narrowest relevant test first, then `./mvnw test` for final verification.
- Do not alter CI/CD behavior unless explicitly requested.
- Do not silently change public endpoint responses or routes.
- Keep workflow changes valid YAML and avoid exposing secret values in logs or shell commands.

## API review guidance

When asked to review the APIs, inspect all REST endpoints and report findings without modifying files unless explicitly asked. Check:

- RESTful routes and HTTP method usage.
- Appropriate status codes and `ResponseEntity` behavior.
- Input validation and malformed request handling.
- Null handling and unhandled exceptions.
- Security risks and accidental exposure of sensitive data.
- Consistent response formats and error handling.
- Test coverage for endpoint behavior and failure cases.
- Separation of controller and service responsibilities.
- Alignment with Spring Boot conventions.

Prioritize findings by severity. For each finding, include the file path and line number, the specific problem, why it matters, a minimal recommended fix, and relevant test cases. If no issues are found, state that clearly and mention any important coverage gaps.
