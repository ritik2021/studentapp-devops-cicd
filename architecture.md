# StudentApp CI/CD Architecture

```mermaid
flowchart TD
    A[GitHub Source Code] --> B

    subgraph Jenkins_EC2
        B[Jenkins Pipeline] --> C[Maven Build]
        C --> D[SonarQube Analysis]
        D --> E{Quality Gate}
        E -->|Pass| F[Docker Image Build]
        E -->|Fail| G[Stop Pipeline]
    end

    F --> H[Docker Hub Registry]

    subgraph Kubernetes_Cluster
        I[Master EC2 - Control Plane]
        subgraph Worker_EC2
            J[StudentApp Pod 1]
            K[StudentApp Pod 2]
            L[NodePort Service 30080]
            L --> J
            L --> K
        end
        I --> J
        I --> K
    end

    B -->|kubectl deployment| I
    H -->|Image Pull| J
    H -->|Image Pull| K
    M[User Browser] --> L
```
