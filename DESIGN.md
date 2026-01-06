# Document Upload POC - AWS Serverless Architecture

## Overview

This POC demonstrates a serverless document upload system using AWS services. The architecture uses presigned URLs for secure, direct-to-S3 uploads, eliminating the need to proxy files through Lambda.

**📊 Visual Architecture**: See [ARCHITECTURE.md](ARCHITECTURE.md) for interactive diagrams including:
- High-level architecture overview
- Detailed upload flow sequence
- Security architecture
- Component interactions
- State diagrams

## Architecture Components

### Core Services

1. **Amazon S3**
   - Document storage bucket
   - Versioning enabled for document history
   - Lifecycle policies for cost optimization
   - Server-side encryption (SSE-S3 or SSE-KMS)

2. **AWS Lambda**
   - Function 1: Generate presigned upload URLs
   - Function 2: Process upload completion notifications (optional)
   - Runtime: Node.js 20.x or Python 3.12

3. **Amazon API Gateway**
   - REST API or HTTP API (HTTP API is cheaper)
   - Endpoints:
     - `POST /uploads/initiate` - Request upload URL
     - `GET /uploads/{uploadId}` - Check upload status
   - CORS configuration for browser uploads
   - API key or Cognito authorization

4. **Amazon DynamoDB** (Optional)
   - Track upload metadata
   - Store upload status and history
   - TTL for automatic cleanup of old records

5. **Amazon EventBridge/S3 Events** (Optional)
   - Trigger post-upload processing
   - Virus scanning, thumbnail generation, etc.

### IAM Roles & Policies

- Lambda execution role with S3 and DynamoDB permissions
- S3 bucket policy allowing presigned URL operations
- API Gateway execution role

## Upload Flow

### Option 1: Presigned URL (Recommended)

```
Client Request Flow:
1. Client → API Gateway → Lambda (Generate Presigned URL)
2. Lambda queries DynamoDB (store upload metadata)
3. Lambda generates S3 presigned POST/PUT URL
4. Lambda ← Returns presigned URL + upload metadata
5. Client uploads directly to S3 using presigned URL
6. S3 triggers EventBridge notification (optional)
7. Lambda processes completion event (update DynamoDB)
```

**Advantages:**
- No file size limits (Lambda has 6MB request limit)
- Better performance (no proxy)
- Lower costs (no Lambda invocation time during upload)
- Progress tracking possible in client

### Option 2: Direct Lambda Upload (Not Recommended)

Only for small files (<6MB) due to Lambda payload limits.

```
Client Request Flow:
1. Client → API Gateway → Lambda (with file in base64)
2. Lambda uploads to S3
3. Lambda updates DynamoDB
4. Lambda ← Returns success response
```

**Disadvantages:**
- 6MB payload limit
- Higher Lambda costs
- No native progress tracking

## Detailed Implementation Design

### 1. S3 Bucket Configuration

```yaml
Bucket Name: doclets-uploads-{env}-{account-id}
Versioning: Enabled
Encryption: AES256 (SSE-S3)
CORS:
  - AllowedOrigins: ['*'] or specific domains
  - AllowedMethods: [PUT, POST]
  - AllowedHeaders: ['*']
  - MaxAgeSeconds: 3000
Lifecycle Rules:
  - Delete incomplete multipart uploads after 7 days
  - Transition to S3-IA after 90 days (if needed)
```

### 2. Lambda Function: Generate Presigned URL

**Purpose:** Create secure, temporary upload URLs

**Input:**
```json
{
  "fileName": "document.pdf",
  "fileType": "application/pdf",
  "fileSize": 1048576,
  "metadata": {
    "userId": "user-123",
    "description": "Contract document"
  }
}
```

**Process:**
1. Validate file type (whitelist: pdf, docx, txt, etc.)
2. Validate file size (max: 100MB)
3. Generate unique file key: `uploads/{userId}/{timestamp}-{uuid}/{fileName}`
4. Create presigned POST URL with:
   - Expiration: 15 minutes
   - Content-Type restriction
   - File size limits
5. Store upload record in DynamoDB (status: 'pending')
6. Return presigned URL and upload metadata

**Output:**
```json
{
  "uploadId": "uuid-v4",
  "uploadUrl": "https://bucket.s3.region.amazonaws.com/...",
  "fields": {
    "key": "uploads/user-123/...",
    "AWSAccessKeyId": "...",
    "policy": "...",
    "signature": "..."
  },
  "expiresAt": "2026-01-01T12:15:00Z"
}
```

### 3. Lambda Function: Process Upload Completion

**Trigger:** S3 Event Notification (ObjectCreated)

**Process:**
1. Extract object key from S3 event
2. Update DynamoDB record (status: 'completed')
3. Optional: Trigger virus scan, generate thumbnail, etc.
4. Send notification (SNS/EventBridge)

### 4. API Gateway Configuration

**Endpoint 1: Initiate Upload**
- Method: `POST /uploads/initiate`
- Authorization: API Key or AWS_IAM or Cognito
- Request validation: JSON schema
- Integration: Lambda (Generate Presigned URL)
- Response: 200 with presigned URL or 400/500 errors

**Endpoint 2: Get Upload Status**
- Method: `GET /uploads/{uploadId}`
- Authorization: Same as above
- Integration: Lambda (Query DynamoDB)
- Response: Upload metadata and status

### 5. DynamoDB Table Schema

**Table Name:** `doclets-uploads`

```
Primary Key: uploadId (String)
Attributes:
  - userId (String) - GSI partition key
  - fileName (String)
  - fileType (String)
  - fileSize (Number)
  - s3Key (String)
  - status (String) - pending, completed, failed
  - createdAt (Number) - Unix timestamp
  - completedAt (Number)
  - metadata (Map)
  - ttl (Number) - For automatic cleanup

GSI: userId-createdAt-index
  - Partition Key: userId
  - Sort Key: createdAt
```

## Infrastructure as Code

### AWS SAM Template Structure

```
template.yaml          # SAM template
functions/
  ├── initiate-upload/
  │   ├── index.js
  │   └── package.json
  └── process-completion/
      ├── index.js
      └── package.json
```

### CloudFormation/SAM Resources

1. S3 Bucket with CORS and policies
2. DynamoDB Table with GSI
3. Lambda Functions (2)
4. IAM Roles and Policies
5. API Gateway (HTTP API)
6. CloudWatch Log Groups
7. S3 Event Notification Configuration

## Security Considerations

1. **Presigned URL Security:**
   - Short expiration (15 minutes)
   - Content-Type restrictions
   - File size limits in policy
   - Bucket policies to prevent unauthorized access

2. **API Security:**
   - API Gateway authorization (API Key/Cognito/IAM)
   - Request throttling and rate limiting
   - Input validation

3. **S3 Security:**
   - Block public access
   - Encryption at rest
   - Versioning enabled
   - Bucket policies with least privilege

4. **Data Privacy:**
   - S3 bucket in specific region for compliance
   - KMS encryption for sensitive documents
   - Access logging enabled

## Cost Optimization

1. **S3:**
   - Use S3 Intelligent-Tiering for varying access patterns
   - Lifecycle policies to transition to Glacier
   - Delete incomplete multipart uploads

2. **Lambda:**
   - Right-size memory allocation (128-512MB likely sufficient)
   - Use ARM64 (Graviton2) for 20% cost savings

3. **API Gateway:**
   - Use HTTP API instead of REST API (70% cheaper)
   - Enable caching for GET requests

4. **DynamoDB:**
   - On-demand pricing for unpredictable workloads
   - Or provisioned with auto-scaling for steady state
   - Enable TTL for automatic cleanup

## Monitoring & Logging

1. **CloudWatch Metrics:**
   - Lambda invocations, errors, duration
   - API Gateway 4xx/5xx errors
   - S3 upload success/failure rates
   - DynamoDB read/write capacity

2. **CloudWatch Logs:**
   - Lambda function logs
   - API Gateway access logs
   - S3 access logs (optional, has cost)

3. **Alarms:**
   - Lambda error rate > threshold
   - API Gateway 5xx errors
   - DynamoDB throttling

4. **X-Ray Tracing:**
   - Enable for Lambda and API Gateway
   - Track end-to-end request flow

## Testing Strategy

1. **Unit Tests:**
   - Lambda function logic
   - Presigned URL generation
   - Input validation

2. **Integration Tests:**
   - API Gateway → Lambda → S3 flow
   - DynamoDB operations
   - S3 event triggers

3. **Load Tests:**
   - Concurrent upload simulation
   - API throttling behavior
   - Cost under load

## Deployment Steps

1. Install AWS SAM CLI
2. Configure AWS credentials
3. Deploy with `sam build && sam deploy --guided`
4. Note API Gateway endpoint URL
5. Test with sample uploads
6. Configure custom domain (optional)

## Future Enhancements

1. **Multipart Upload Support:**
   - For files >100MB
   - Generate presigned URLs for each part
   - Track part upload progress

2. **Virus Scanning:**
   - Integrate ClamAV Lambda layer
   - Scan on upload completion
   - Move to quarantine bucket if infected

3. **Document Processing:**
   - PDF preview generation
   - Text extraction for search
   - Format conversion

4. **Advanced Features:**
   - Upload resumption
   - Client-side encryption
   - Digital signatures
   - Audit trail

## Sample Client Implementation

```javascript
// 1. Request presigned URL
const response = await fetch('https://api.example.com/uploads/initiate', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': 'YOUR_API_KEY'
  },
  body: JSON.stringify({
    fileName: 'document.pdf',
    fileType: 'application/pdf',
    fileSize: file.size
  })
});

const { uploadUrl, fields, uploadId } = await response.json();

// 2. Upload directly to S3
const formData = new FormData();
Object.entries(fields).forEach(([key, value]) => {
  formData.append(key, value);
});
formData.append('file', file);

await fetch(uploadUrl, {
  method: 'POST',
  body: formData
});

// 3. Verify upload status
const status = await fetch(`https://api.example.com/uploads/${uploadId}`, {
  headers: { 'x-api-key': 'YOUR_API_KEY' }
});
```

## References

- [AWS S3 Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [AWS SAM Documentation](https://docs.aws.amazon.com/serverless-application-model/)
- [API Gateway HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
