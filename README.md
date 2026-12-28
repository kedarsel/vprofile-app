# VProfile App

VProfile is a Java Spring MVC web application packaged as a WAR and served by Apache Tomcat. The application integrates with MySQL, Memcached, RabbitMQ, and Elasticsearch.

## Technology

- Java 21 toolchain; Maven compiler source and target are currently set to Java 17 in `pom.xml`
- Maven WAR packaging
- Spring Framework / Spring MVC
- Tomcat 10 with JDK 21 in the application container
- MySQL, Memcached, RabbitMQ, and Elasticsearch integrations

## Prerequisites

- JDK 21
- Maven 3.9 or later
- Docker, if building or running the application container
- Running application dependencies: MySQL, Memcached, RabbitMQ, and Elasticsearch

The default service hostnames and credentials are configured in `src/main/resources/application.properties`. Adjust them for your environment before running the application. Do not use the example/default credentials in production.

## Build and Test

Run the unit tests and package the WAR:

```bash
mvn clean verify
```

Generate the Checkstyle report used by CI:

```bash
mvn checkstyle:checkstyle
```

The packaged artifact is `target/vprofile-v2.war`.

## Run with Docker

Build the image from the repository root:

```bash
docker build -f Docker-files/app/multistage/Dockerfile -t vprofileapp:local .
```

Run the application container:

```bash
docker run --rm -p 8080:8080 vprofileapp:local
```

Open <http://localhost:8080>. The application container does not start the database, cache, message broker, or Elasticsearch; those services must be reachable using the configured hostnames and ports.

The database Dockerfile initializes a MySQL database named `accounts` from `Docker-files/db/db_backup.sql` when the container's data directory is first initialized.

## CI/CD

The GitHub Actions workflow is `.github/workflows/ci.yml`:

- Pull requests targeting `main` run Maven verification and Checkstyle report generation, then scan with the self-hosted SonarQube server and check its quality gate.
- Pushes to `main` build the Docker image, push a 7-character commit-SHA tag and `latest` to Amazon ECR, then update `app.image` and `app.tag` in `helm/vprofile/values.yaml` in the Helm repository.
- Pushes to feature branches do not match the workflow triggers. Docker and Helm jobs only run on pushes to `main`.

Configure these GitHub Actions repository variables:

| Variable | Purpose |
| --- | --- |
| `AWS_REGION` | AWS region for ECR, for example `us-east-1` |
| `ECR_REPOSITORY` | ECR repository name, for example `vprofileappimg` |
| `HELM_REPO_NAME` | Helm repository name, for example `vprofile-helm`; the workflow clones it under the current GitHub repository owner |
| `SONAR_HOST_URL` | Base URL of the self-hosted SonarQube server |

Configure these GitHub Actions secrets:

| Secret | Purpose |
| --- | --- |
| `SONAR_TOKEN` | Authentication token for SonarQube analysis and quality-gate checks |
| `AWS_ACCESS_KEY_ID` | AWS credentials for ECR operations |
| `AWS_SECRET_ACCESS_KEY` | AWS credentials for ECR operations |
| `HELM_REPO_USER` | Username used to authenticate to the Helm repository |
| `GITOPS_PAT` | Personal access token with permission to clone and push to the Helm repository |

The target repository must contain `helm/vprofile/values.yaml` with `app.image` and `app.tag` fields. Configure branch protection on `main` to require the PR workflow check so a failed quality gate blocks merging.
