# StudentApp - End-to-End DevOps CI/CD Pipeline on AWS

## Project Overview

Implemented an end-to-end CI/CD pipeline for a Java-based
Student Registration application using Jenkins, Maven,
SonarQube, Docker, Docker Hub and Kubernetes on AWS EC2.

The pipeline automates application building, code quality
analysis, containerization and Kubernetes deployment.

Jenkins Poll SCM was configured to detect source code changes
and automatically trigger builds. Automatic triggering was
successfully validated using a separate test pipeline.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu | Linux operating system |
| Git & GitHub | Source code management |
| Jenkins | CI/CD automation |
| Poll SCM | Automatic build triggering |
| Maven | Java application build |
| SonarQube | Static code analysis and Quality Gate |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| Apache Tomcat | Java application server |
| Kubernetes | Container orchestration |
| Flannel | Kubernetes pod networking |
| RBAC | Kubernetes access control |

## Project Architecture

The infrastructure consists of three AWS EC2 instances:

- Jenkins server with Docker and SonarQube
- Kubernetes control-plane node
- Kubernetes worker node

```mermaid
flowchart TD
    A[GitHub Source Code] --> B[Poll SCM - Change Detection]
    B --> C[Jenkins Pipeline]
    C --> D[Maven Build]
    D --> E[SonarQube Analysis]
    E --> F{Quality Gate}
    F -->|Pass| G[Docker Build]
    F -->|Fail| H[Stop Pipeline]
    G --> I[Docker Hub]
    I --> J[Kubernetes Deployment]
    J --> K[Two Application Pods]
    L[NodePort Service 30080] --> K
    M[User Browser] --> L
```

[Detailed Architecture](architecture.md)

## CI/CD Pipeline Stages

1. Detect source code changes using Poll SCM.
2. Checkout application source code from GitHub.
3. Build the Java WAR file using Maven.
4. Perform SonarQube static code analysis.
5. Validate the SonarQube Quality Gate.
6. Build the Docker image using Apache Tomcat.
7. Push the build-number-tagged image to Docker Hub.
8. Update the Kubernetes deployment.
9. Verify the deployment rollout and pod status.

The initial end-to-end pipeline was triggered manually.
Poll SCM was configured afterward to enable automatic
build triggering when source code changes are detected.

## Poll SCM - Automatic Build Trigger

Jenkins Poll SCM periodically checks the configured GitHub
repository for source code changes.

### Configuration

```groovy
triggers {
    pollSCM('H/5 * * * *')
}
```

This configuration checks the repository approximately
every five minutes and triggers a build when changes
are detected.

### Implementation and Validation

- Enabled Poll SCM in the original StudentApp pipeline.
- Verified successful polling of the GitHub source repository.
- Confirmed that no unnecessary builds were triggered when no changes were detected.
- Created a temporary GitHub repository and Jenkins pipeline to safely validate automatic triggering.
- Executed the initial test build manually to establish the Git commit baseline.
- Modified the temporary repository README and committed the changes.
- Jenkins automatically detected the new commit and triggered Build #2.
- Verified the successful build through Jenkins console output.
- Deleted the temporary Jenkins pipeline and GitHub repository after testing.

### Poll SCM Test Results

| Metric | Result |
|---|---|
| Polling Schedule | H/5 * * * * |
| StudentApp SCM Polling | Successful |
| Unchanged Repository | No build triggered |
| Initial Test Build | #1 - SUCCESS |
| Automatic Test Build | #2 - SUCCESS |
| Build Trigger | Started by an SCM change |
| Automatic Build Duration | 1.7 seconds |
| Temporary Test Resources | Deleted |

Automatic triggering was validated independently using
a temporary test pipeline. Automatic end-to-end StudentApp
deployment following a new application source code commit
has not been tested.

## Security Implementation

- Jenkins Credentials used for authentication.
- Docker Hub Personal Access Token used for image pushes.
- SonarQube authentication token stored securely in Jenkins.
- Namespace-scoped Kubernetes RBAC permissions.
- Short-lived Kubernetes ServiceAccount token.
- Certificate-verified Kubernetes API connection.
- AWS Security Groups for network access control.
- Sensitive files excluded using .gitignore.
- Temporary Kubernetes token files removed after configuration.

## Project Results

| Metric | Result |
|---|---|
| Jenkins Build | #4 - SUCCESS |
| Pipeline Duration | 57 seconds |
| SonarQube Quality Gate | Passed |
| Lines of Code | 452 |
| Code Issues | 17 |
| Code Duplication | 3.7% |
| Code Coverage | 0.0% |
| Kubernetes Nodes | 2 Ready |
| Application Replicas | 2/2 Ready |
| Docker Image Tag | 4 |
| Application Access | Verified |
| Poll SCM Configuration | Enabled |
| Automatic Trigger Test | Successful - Separate Test Pipeline |

## Project Screenshots

### Jenkins CI/CD Pipeline

![Jenkins Pipeline](screenshots/jenkins-pipeline-success.png)

### SonarQube Code Quality Analysis

![SonarQube Analysis](screenshots/sonarqube-analysis.png)

### Kubernetes Deployment

![Kubernetes Deployment](screenshots/kubernetes-deployment.png)

### StudentApp Running Successfully

![StudentApp](screenshots/studentapp-deployment.png)

### StudentApp Poll SCM Verification

Successful polling of the original StudentApp repository.
No unnecessary build was triggered because no changes
were detected.

![Poll SCM Verification](screenshots/poll-scm-verification.png)

### Automatic Build Trigger Test

Successful automatic triggering of the temporary Jenkins
pipeline following a new GitHub commit.

![Poll SCM Automatic Trigger](screenshots/poll-scm-automatic-trigger.png)

### Poll SCM Console Output

Console output confirming that the test pipeline was
started by an SCM change and completed successfully.

![Poll SCM Console Output](screenshots/poll-scm-console-output.png)

## Repository Structure

```text
studentapp-devops-cicd/
├── Jenkinsfile
├── Dockerfile
├── README.md
├── architecture.md
├── .gitignore
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── rbac.yaml
└── screenshots/
    ├── jenkins-pipeline-success.png
    ├── sonarqube-analysis.png
    ├── kubernetes-deployment.png
    ├── studentapp-deployment.png
    ├── poll-scm-verification.png
    ├── poll-scm-automatic-trigger.png
    └── poll-scm-console-output.png
```

## Key Learnings

- AWS EC2 infrastructure configuration
- Linux server administration
- Jenkins declarative pipelines
- GitHub source code integration
- Poll SCM configuration and automatic build triggering
- Git commit-based change detection
- Maven build automation
- SonarQube Quality Gate integration
- Docker image creation and versioning
- Kubernetes cluster setup using kubeadm
- Kubernetes Deployment and NodePort Services
- ServiceAccount and RBAC configuration
- Kubernetes authentication token renewal
- Deployment rollout verification
- CI/CD troubleshooting
- Infrastructure restart and resource management

## Limitations and Future Improvements

- Validate automatic end-to-end StudentApp deployment following an application source code change.
- Implement GitHub webhook-based triggering as an alternative to Poll SCM.
- Add automated tests and improve code coverage.
- Resolve existing SonarQube code issues.
- Configure persistent SonarQube storage and an external database.
- Implement HTTPS and Kubernetes Ingress.
- Add monitoring using Prometheus and Grafana.
- Improve Kubernetes authentication and credential lifecycle management.

This is a learning environment, not a production deployment.
Application page accessibility was verified, but registration
form submission and database functionality were not tested.

The Jenkinsfile preserves the successful inline pipeline logic
and includes the subsequently configured Poll SCM trigger.

The standalone Dockerfile is provided for reference.
The exported repository files and updated Jenkinsfile have
not been independently executed as a new deployment.

## Source Code Attribution

Original StudentApp application source:
https://github.com/khushiramsingh680/studentapp

This portfolio repository focuses on the DevOps infrastructure,
CI/CD pipeline, containerization and Kubernetes deployment
implementation rather than original application development.