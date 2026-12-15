# spring-boot-vaadin-crud

Vaadin is a Java framework that simplifies front-end development by providing a rich set of reusable UI components and
layouts. In this Spring Boot and Vaadin tutorial, we will explore the process of developing a basic CRUD application.

[![CI/CD](https://github.com/hendisantika/spring-boot-vaadin-crud/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/hendisantika/spring-boot-vaadin-crud/actions/workflows/ci-cd.yml)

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

By default the H2 database lives in memory, so data is reset on every restart (4 sample persons are inserted at
startup). See [Configuration](#configuration-environment-variables) to use another database.

### Configuration (environment variables)

The database connection is configured through environment variables, so anyone running the service can change it
without touching the code (see [`.env.example`](.env.example)):

| Variable      | Default                  | Description                                                        |
|---------------|--------------------------|--------------------------------------------------------------------|
| `DB_URL`      | `jdbc:h2:mem:person_db`  | JDBC URL (driver & dialect are detected from it)                   |
| `DB_USERNAME` | `yu71`                   | Database username                                                  |
| `DB_PASSWORD` | `53cret`                 | Database password                                                  |
| `DB_DDL_AUTO` | `update`                 | Hibernate schema mode: `update`, `create`, `validate`, `none`, ... |
| `DB_SHOW_SQL` | `true`                   | Log SQL statements                                                 |

Only the H2 driver is bundled; to use another database (e.g. PostgreSQL) add its JDBC driver to `pom.xml`.

```shell
# Local
DB_URL=jdbc:h2:file:./data/person_db DB_USERNAME=admin DB_PASSWORD=secret ./mvnw spring-boot:run

# Docker
docker run -d --name vaadin-crud -p 8080:8080 --env-file .env hendisantika/spring-boot-vaadin-crud:<run number>
```

**Dev server:** the deploy job starts the container with `--env-file ~/vaadin-crud/.env` (created empty on the first
deploy). To change the database, edit that file on the server and restart the container:

```shell
nano ~/vaadin-crud/.env          # set DB_URL / DB_USERNAME / DB_PASSWORD
IMAGE=$(docker inspect -f '{{.Config.Image}}' vaadin-crud)   # currently deployed run-number tag
docker rm -f vaadin-crud && docker run -d --name vaadin-crud --restart unless-stopped \
  --env-file ~/vaadin-crud/.env -p 8090:8080 "$IMAGE"
```

The values are kept on the server, so later deploys keep using them.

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
docker build -t hendisantika/spring-boot-vaadin-crud:local .
docker run -d --name vaadin-crud -p 8080:8080 hendisantika/spring-boot-vaadin-crud:local
```

Published images are tagged **only** with the GitHub Actions run number (no `latest`):
`hendisantika/spring-boot-vaadin-crud:<github run number>`. To roll back on the dev server, start an older run number
instead, e.g. `hendisantika/spring-boot-vaadin-crud:2`.

### CI/CD (GitHub Actions)

All CI/CD lives in a single workflow, `.github/workflows/ci-cd.yml`:

| Event                     | Build & test (JDK 25) | Dependency graph | Docker image   | Deploy to dev server |
|---------------------------|-----------------------|------------------|----------------|----------------------|
| Pull request to `main`    | ✅                     | –                | build only     | –                    |
| Push to `main` / manual   | ✅                     | ✅                | build & push   | ✅                    |

The image is tagged with `github.run_number`. The deploy job pulls that tag on the server and (re)starts the
`vaadin-crud` container on port `8090` with the server-side `~/vaadin-crud/.env` file, then runs a health check.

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
