# spring-boot-vaadin-crud

Vaadin is a Java framework that simplifies front-end development by providing a rich set of reusable UI components and
layouts. In this Spring Boot and Vaadin tutorial, we will explore the process of developing a basic CRUD application.

[![Java CI with Maven](https://github.com/hendisantika/spring-boot-vaadin-crud/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/spring-boot-vaadin-crud/actions/workflows/maven.yml)
[![Build, Push & Deploy](https://github.com/hendisantika/spring-boot-vaadin-crud/actions/workflows/deploy.yml/badge.svg)](https://github.com/hendisantika/spring-boot-vaadin-crud/actions/workflows/deploy.yml)

### Tech Stack

* Java 25 (Eclipse Temurin)
* Spring Boot 4.2 (Spring Data JPA, DevTools)
* Vaadin 25 (Flow)
* H2 in-memory database
* Lombok
* Maven Wrapper
* Docker & GitHub Actions

### Basic Layouts

The Vaadin UI components are created inside a Layout. Layouts decide how components are positioned in the browser
window.

![Vaadin Layout](img/layout.png "Vaadin Layout")

Vaadin provides several layout components and each has its own purpose and usage.

* AppLayout: includes a header, a sidebar or menu, and a content area where the main content of the application is
  displayed.
* VerticalLayout: displays components vertically in a top-down order or to stack components vertically.
* HorizontalLayout: displays components horizontally in a left-to-right order or to align components horizontally.
* GridLayout: divides the available space into a grid of cells for creating more complex grid-based layouts.
* FormLayout: organizes components in a single column with their captions for creating forms or vertical layouts with
  captions.
* SplitLayout: divides the available space into two or more resizable areas.
* Tabs: organizes components into separate tabs for creating multi-tab views.
  In this tutorial, we are using the VerticalLayout implementation.

### Things todo list

Requirements: **JDK 25** (Maven is provided by the wrapper; Node.js is downloaded automatically by Vaadin).

1. Clone this repository: `git clone https://github.com/hendisantika/spring-boot-vaadin-crud.git`
2. Navigate to the folder: `cd spring-boot-vaadin-crud`
3. Run the application in development mode: `./mvnw clean spring-boot:run`
4. Open your favorite browser: http://localhost:8080

The H2 database lives in memory, so data is reset on every restart (4 sample persons are inserted at startup).

### Build & Test

```shell
./mvnw clean verify
```

`package` runs the `vaadin-maven-plugin` `build-frontend` goal, so the resulting jar contains the production frontend
bundle and runs in production mode:

```shell
./mvnw clean package
java -jar target/vaadin-crud-0.0.1-SNAPSHOT.jar
```

### Docker

The `Dockerfile` packages the jar built above on top of `eclipse-temurin:25-jre-alpine`:

```shell
./mvnw clean package
docker build -t hendisantika/spring-boot-vaadin-crud .
docker run -d --name vaadin-crud -p 8080:8080 hendisantika/spring-boot-vaadin-crud
```

Published images: `hendisantika/spring-boot-vaadin-crud:<github run number>` and `:latest`.

### CI/CD (GitHub Actions)

| Workflow                               | Trigger                       | What it does                                                                  |
|----------------------------------------|-------------------------------|-------------------------------------------------------------------------------|
| `.github/workflows/maven.yml`          | push & pull request to `main` | Build & test with JDK 25                                                      |
| `.github/workflows/deploy.yml`         | push to `main`, manual        | Build jar, build & push Docker image, deploy container to the dev server      |

The image is tagged with `github.run_number`. The deploy job pulls that tag on the server and (re)starts the
`vaadin-crud` container on port `8090`, then runs a health check.

Required repository secrets (*Settings → Secrets and variables → Actions*):

| Secret               | Description                                     |
|----------------------|-------------------------------------------------|
| `DOCKERHUB_USERNAME` | Docker Hub username (`hendisantika`)            |
| `DOCKERHUB_TOKEN`    | Docker Hub personal access token (Read & Write) |
| `SSH_HOST`           | Dev server host                                 |
| `SSH_PORT`           | Dev server SSH port                             |
| `SSH_USER`           | Dev server SSH user (member of `docker` group)  |
| `SSH_PRIVATE_KEY`    | Private key authorized on the dev server        |

When the Docker Hub secrets are missing the image is only built (not pushed); when any secret is missing the deploy
job is skipped, so the workflow stays green.

### Dependabot

`.github/dependabot.yml` keeps dependencies up to date:

* **Maven**: daily, grouped by Spring, Vaadin and Maven plugins
* **GitHub Actions**: weekly, all actions in one grouped PR
* **Docker**: weekly base image updates (stays on JDK 25 major)

### Image Screen shot

Add New Person

![Add New Person](img/index1.png "Add New Person")

![Add New Person](img/index2.png "Add New Person")

![Add New Person](img/index3.png "Add New Person")
