# StudentApp CI/CD Architecture

```mermaid
flowchart TD
    A[GitHub Source Code]

    subgraph Jenkins_EC2
        P[Poll SCM - Every 5 Minutes]
        Q{New Changes Detected?}
        P --> Q
        Q -->|No| R[Wait for Next Poll]
        R --> P
        Q -->|Yes| B[Jenkins Pipeline]
        B --> C[Maven Build]
        C --> D[SonarQube Analysis]
        D --> E{Quality Gate}
        E -->|Pass| F[Docker Image Build]
        E -->|Fail| G[Stop Pipeline]
    end

    P -->|Check Repository| A
    A -->|Commit Information| Q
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

## Automatic Trigger Mechanism

Jenkins Poll SCM checks the GitHub source repository
approximately every five minutes.

- No changes: Jenkins waits for the next polling cycle.
- New changes: Jenkins automatically triggers the pipeline.

## Validation Status

- End-to-end StudentApp pipeline execution verified.
- StudentApp SCM polling verified.
- Automatic build triggering verified using a separate temporary test pipeline.
- Automatic end-to-end StudentApp deployment following a new source code commit remains untested.
