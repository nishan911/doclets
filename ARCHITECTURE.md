# AWS Architecture Diagrams

This file contains interactive Mermaid diagrams for the Doclets document upload system. These diagrams render automatically in GitHub, GitLab, VS Code (with extension), and many documentation platforms.

**📄 Text-Only Version**: See [ARCHITECTURE-ASCII.txt](ARCHITECTURE-ASCII.txt) for terminal-friendly diagrams.

## High-Level Architecture

```mermaid
graph TB
    subgraph "Client"
        User[User/Browser]
    end

    subgraph "AWS Cloud"
        subgraph "API Layer"
            APIG[API Gateway<br/>HTTP API]
        end

        subgraph "Compute Layer"
            Lambda1[Lambda Function<br/>Initiate Upload<br/>Generate Presigned URL]
            Lambda2[Lambda Function<br/>Process Completion<br/>Event Handler]
        end

        subgraph "Storage Layer"
            S3[(S3 Bucket<br/>Document Storage)]
            DDB[(DynamoDB<br/>Upload Metadata)]
        end

        subgraph "Event Layer"
            S3Events[S3 Event<br/>Notifications]
            EventBridge[EventBridge<br/>Optional]
        end

        subgraph "Security"
            IAM[IAM Roles<br/>& Policies]
            Cognito[Amazon Cognito<br/>Optional Auth]
        end

        subgraph "Monitoring"
            CW[CloudWatch<br/>Logs & Metrics]
            XRay[X-Ray<br/>Tracing]
        end
    end

    User -->|1. POST /uploads/initiate| APIG
    APIG -->|2. Invoke| Lambda1
    Lambda1 -->|3. Store metadata| DDB
    Lambda1 -->|4. Generate presigned URL| S3
    Lambda1 -->|5. Return URL| APIG
    APIG -->|6. Response| User
    User -->|7. Direct upload| S3
    S3 -->|8. Object created event| S3Events
    S3Events -->|9. Trigger| Lambda2
    Lambda2 -->|10. Update status| DDB
    Lambda2 -.->|Optional| EventBridge

    IAM -.->|Authorize| Lambda1
    IAM -.->|Authorize| Lambda2
    Cognito -.->|Authenticate| APIG

    Lambda1 -->|Logs| CW
    Lambda2 -->|Logs| CW
    APIG -->|Logs| CW
    Lambda1 -.->|Traces| XRay
    Lambda2 -.->|Traces| XRay

    style User fill:#e1f5ff
    style APIG fill:#ff9900
    style Lambda1 fill:#ff9900
    style Lambda2 fill:#ff9900
    style S3 fill:#569A31
    style DDB fill:#3b48cc
    style IAM fill:#dd344c
    style CW fill:#ff9900
```

## Detailed Upload Flow

```mermaid
sequenceDiagram
    autonumber
    participant Client as Client/Browser
    participant API as API Gateway
    participant L1 as Lambda: Initiate Upload
    participant DDB as DynamoDB
    participant S3 as S3 Bucket
    participant Event as S3 Events
    participant L2 as Lambda: Process Completion

    rect rgb(230, 240, 255)
        Note over Client,L1: Phase 1: Request Upload URL
        Client->>API: POST /uploads/initiate<br/>{fileName, fileType, fileSize}
        API->>L1: Invoke with request data

        L1->>L1: Validate file type & size
        L1->>L1: Generate unique uploadId & S3 key

        L1->>DDB: PutItem<br/>{uploadId, status: pending, metadata}
        DDB-->>L1: Success

        L1->>S3: Generate presigned POST URL<br/>(15 min expiration)
        S3-->>L1: Presigned URL + fields

        L1-->>API: Return {uploadId, uploadUrl, fields}
        API-->>Client: 200 OK with upload details
    end

    rect rgb(240, 255, 240)
        Note over Client,S3: Phase 2: Direct Upload to S3
        Client->>S3: POST to presigned URL<br/>with file + signed fields
        S3->>S3: Validate signature & policy
        S3->>S3: Store object
        S3-->>Client: 204 No Content (Success)
    end

    rect rgb(255, 245, 230)
        Note over S3,L2: Phase 3: Post-Upload Processing
        S3->>Event: ObjectCreated:Put event
        Event->>L2: Trigger Lambda

        L2->>L2: Extract S3 key from event
        L2->>DDB: UpdateItem<br/>{uploadId, status: completed}
        DDB-->>L2: Success

        L2->>L2: Optional: Trigger virus scan,<br/>thumbnail generation, etc.
        L2-->>Event: Success
    end

    rect rgb(255, 240, 245)
        Note over Client,DDB: Phase 4: Verify Upload (Optional)
        Client->>API: GET /uploads/{uploadId}
        API->>L1: Invoke status check
        L1->>DDB: GetItem {uploadId}
        DDB-->>L1: Upload record
        L1-->>API: Return status & metadata
        API-->>Client: 200 OK {status: completed}
    end
```

## Component Interaction Details

```mermaid
graph LR
    subgraph "Upload Initiation"
        A1[Validate Request] --> A2[Generate Upload ID]
        A2 --> A3[Create DynamoDB Record]
        A3 --> A4[Generate Presigned URL]
        A4 --> A5[Return to Client]
    end

    subgraph "S3 Presigned URL Policy"
        B1[Content-Type Match]
        B2[File Size Limit]
        B3[Expiration Time]
        B4[Bucket & Key]
        B1 & B2 & B3 & B4 --> B5[Policy Validation]
    end

    subgraph "Upload Completion"
        C1[S3 Event Trigger] --> C2[Extract Metadata]
        C2 --> C3[Update DynamoDB]
        C3 --> C4[Emit EventBridge Event]
        C4 --> C5[Additional Processing]
    end

    style A1 fill:#fff4e6
    style A5 fill:#e6f7ff
    style B5 fill:#ffe6e6
    style C5 fill:#e6ffe6
```

## Security Architecture

```mermaid
graph TB
    subgraph "Authentication & Authorization"
        Client[Client Request]

        subgraph "API Gateway Security"
            Auth{Authentication<br/>Method}
            Auth -->|Option 1| APIKey[API Key]
            Auth -->|Option 2| Cognito[Amazon Cognito]
            Auth -->|Option 3| IAM[IAM/SigV4]
        end

        subgraph "Lambda Security"
            ExecRole[Lambda Execution<br/>Role]
            ResPolicy[Resource-based<br/>Policy]
        end

        subgraph "S3 Security"
            BucketPolicy[Bucket Policy]
            Encryption[SSE-S3/SSE-KMS<br/>Encryption]
            BlockPublic[Block Public<br/>Access]
            Presigned[Presigned URL<br/>Validation]
        end

        subgraph "DynamoDB Security"
            DDBPolicy[IAM Policy]
            DDBEncrypt[Encryption at Rest]
        end
    end

    Client --> Auth
    APIKey --> ExecRole
    Cognito --> ExecRole
    IAM --> ExecRole

    ExecRole -->|S3 Permissions| BucketPolicy
    ExecRole -->|DDB Permissions| DDBPolicy

    BucketPolicy --> Encryption
    BucketPolicy --> BlockPublic
    BucketPolicy --> Presigned

    DDBPolicy --> DDBEncrypt

    style Auth fill:#ff9900
    style ExecRole fill:#dd344c
    style BucketPolicy fill:#569A31
    style Encryption fill:#569A31
    style DDBPolicy fill:#3b48cc
```

## Data Flow - Upload States

```mermaid
stateDiagram-v2
    [*] --> RequestInitiated: Client requests upload

    RequestInitiated --> ValidationInProgress: Lambda validates request

    ValidationInProgress --> ValidationFailed: Invalid file type/size
    ValidationInProgress --> PendingUpload: Valid request

    ValidationFailed --> [*]: Return 400 error

    PendingUpload --> DynamoDBRecordCreated: Store metadata
    DynamoDBRecordCreated --> PresignedURLGenerated: Generate URL
    PresignedURLGenerated --> UploadInProgress: Client receives URL

    UploadInProgress --> UploadFailed: S3 rejects (expired/invalid)
    UploadInProgress --> UploadCompleted: S3 accepts file

    UploadFailed --> [*]: Client retries or abandons

    UploadCompleted --> ProcessingEvent: S3 triggers Lambda
    ProcessingEvent --> StatusUpdated: Update DynamoDB
    StatusUpdated --> NotificationSent: Optional notifications
    NotificationSent --> [*]: Upload complete

    note right of PendingUpload
        DynamoDB status: 'pending'
        Presigned URL valid for 15 min
    end note

    note right of UploadCompleted
        DynamoDB status: 'completed'
        S3 object exists
    end note
```

## AWS Service Cost Breakdown

```mermaid
graph LR
    subgraph "Request Costs"
        API[API Gateway<br/>HTTP API<br/>$1.00/million]
        L1Cost[Lambda Initiate<br/>~$0.20/million invokes]
    end

    subgraph "Storage Costs"
        S3Cost[S3 Storage<br/>$0.023/GB/month]
        DDBCost[DynamoDB<br/>On-demand or<br/>Provisioned]
    end

    subgraph "Data Transfer"
        S3Transfer[S3 Upload<br/>Free inbound]
        Download[S3 Download<br/>$0.09/GB outbound]
    end

    subgraph "Additional"
        L2Cost[Lambda Process<br/>~$0.20/million invokes]
        CWCost[CloudWatch<br/>Logs & Metrics]
    end

    style API fill:#ff9900
    style L1Cost fill:#ff9900
    style S3Cost fill:#569A31
    style DDBCost fill:#3b48cc
```

## Infrastructure as Code Structure

```mermaid
graph TB
    subgraph "SAM Template"
        Template[template.yaml]

        Template --> Resources

        subgraph Resources
            R1[S3 Bucket]
            R2[DynamoDB Table]
            R3[Lambda Functions]
            R4[API Gateway]
            R5[IAM Roles]
            R6[CloudWatch Logs]
        end
    end

    subgraph "Lambda Functions"
        F1[functions/initiate-upload/]
        F2[functions/process-completion/]
    end

    subgraph "Configuration"
        C1[samconfig.toml]
        C2[Environment Variables]
        C3[Parameter Overrides]
    end

    Template -.-> F1
    Template -.-> F2
    Template -.-> C1
    C1 --> C2
    C1 --> C3

    style Template fill:#ff9900
    style R1 fill:#569A31
    style R2 fill:#3b48cc
    style R3 fill:#ff9900
```

## Deployment Pipeline (Future)

```mermaid
graph LR
    subgraph "Development"
        Code[Code Changes] --> Git[Git Push]
    end

    subgraph "CI/CD Pipeline"
        Git --> Build[Build & Test]
        Build --> Package[SAM Package]
        Package --> Deploy{Deploy Stage}
    end

    subgraph "Environments"
        Deploy -->|Dev| Dev[Dev Stack]
        Deploy -->|Staging| Staging[Staging Stack]
        Deploy -->|Prod| Prod[Production Stack]
    end

    subgraph "Post-Deploy"
        Dev --> Test1[Integration Tests]
        Staging --> Test2[E2E Tests]
        Prod --> Monitor[Monitoring]
    end

    style Code fill:#e1f5ff
    style Build fill:#ff9900
    style Prod fill:#569A31
```

## How to View These Diagrams

### Option 1: GitHub/GitLab
Push this file to GitHub/GitLab - Mermaid diagrams render automatically.

### Option 2: VS Code
Install "Markdown Preview Mermaid Support" extension.

### Option 3: Online Viewers
- https://mermaid.live/
- Copy and paste the diagram code

### Option 4: Export as Image
Using Mermaid CLI:
```bash
npm install -g @mermaid-js/mermaid-cli
mmdc -i ARCHITECTURE.md -o architecture-diagram.png
```

### Option 5: Documentation Sites
Mermaid is supported in:
- GitBook
- Docusaurus
- VuePress
- MkDocs (with plugin)
