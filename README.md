# StudentApp - End-to-End DevOps CI/CD Pipeline on AWS

## Project Overview

Implemented an end-to-end CI/CD pipeline for a Java-based
Student Registration application using Jenkins, Maven,
SonarQube, Docker, Docker Hub and Kubernetes on AWS EC2.

The pipeline automates application building, code quality
analysis, containerization and Kubernetes deployment.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu | Linux operating system |
| Git & GitHub | Source code management |
| Jenkins | CI/CD automation |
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
    A[GitHub Source Code] --> B[Jenkins]
    B --> C[Maven Build]
    C --> D[SonarQube Analysis]
    D --> E{Quality Gate}
    E -->|Pass| F[Docker Build]
    E -->|Fail| G[Stop Pipeline]
    F --> H[Docker Hub]
    H --> I[Kubernetes Deployment]
    I --> J[Two Application Pods]
    K[NodePort Service 30080] --> J
    L[User Browser] --> K
```

[Detailed Architecture](architecture.md)

## CI/CD Pipeline Stages

1. Checkout application source code from GitHub.
2. Build the Java WAR file using Maven.
3. Perform SonarQube static code analysis.
4. Validate the SonarQube Quality Gate.
5. Build the Docker image using Apache Tomcat.
6. Push the build-number-tagged image to Docker Hub.
7. Update the Kubernetes deployment.
8. Verify the deployment rollout and pod status.

The pipeline was triggered manually through Jenkins.

## Security Implementation

- Jenkins Credentials used for authentication.
- Docker Hub Personal Access Token used for image pushes.
- SonarQube authentication token stored securely in Jenkins.
- Namespace-scoped Kubernetes RBAC permissions.
- Short-lived Kubernetes ServiceAccount token.
- Certificate-verified Kubernetes API connection.
- AWS Security Groups for network access control.
- Sensitive files excluded using .gitignore.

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

## Project Screenshots

### Jenkins CI/CD Pipeline

![Jenkins Pipeline](screenshots/jenkins-pipeline-success.png)

### SonarQube Code Quality Analysis

![SonarQube Analysis](screenshots/sonarqube-analysis.png)

### Kubernetes Deployment

![Kubernetes Deployment](screenshots/kubernetes-deployment.png)

### StudentApp Running Successfully

![StudentApp](screenshots/studentapp-deployment.png)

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
    └── studentapp-deployment.png
```

## Key Learnings

- AWS EC2 infrastructure configuration
- Linux server administration
- Jenkins declarative pipelines
- Maven build automation
- SonarQube Quality Gate integration
- Docker image creation and versioning
- Kubernetes cluster setup using kubeadm
- Kubernetes Deployment and NodePort Services
- ServiceAccount and RBAC configuration
- Deployment rollout verification
- CI/CD troubleshooting

## Limitations and Future Improvements

- Configure automated GitHub webhook triggers.
- Add automated tests and improve code coverage.
- Resolve existing SonarQube code issues.
- Configure persistent SonarQube storage and an external database.
- Implement HTTPS and Kubernetes Ingress.
- Add monitoring using Prometheus and Grafana.

This is a learning environment, not a production deployment.
Application page accessibility was verified, but registration
form submission and database functionality were not tested.

The Jenkinsfile preserves the successful inline pipeline logic.
The standalone Dockerfile is provided for reference.
The exported repository files have not been independently
executed as a new deployment.

## Source Code Attribution

Original StudentApp application source:
https://github.com/khushiramsingh680/studentapp

This portfolio repository focuses on the DevOps infrastructure,
CI/CD pipeline, containerization and Kubernetes deployment
implementation rather than original application development.
