# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Doclets** is a proof of concept for a serverless document upload system using AWS services. The architecture uses presigned S3 URLs for direct client-to-S3 uploads, eliminating the need to proxy files through Lambda.

## Architecture

See `DESIGN.md` for the complete architecture design. Key components:

- **S3**: Document storage with versioning and encryption
- **Lambda**: Generate presigned URLs and process upload events
- **API Gateway**: HTTP API for upload initiation and status checks
- **DynamoDB**: Track upload metadata and status
- **EventBridge/S3 Events**: Optional post-upload processing triggers

## Development Commands

*Note: Update this section once infrastructure code is implemented*

### AWS SAM

```bash
# Install dependencies for Lambda functions
cd functions/initiate-upload && npm install
cd functions/process-completion && npm install

# Build SAM application
sam build

# Deploy to AWS (first time)
sam deploy --guided

# Deploy updates
sam deploy

# Test locally
sam local start-api
sam local invoke InitiateUploadFunction --event events/test-event.json

# View logs
sam logs -n InitiateUploadFunction --tail

# Delete stack
sam delete
```

### Testing

```bash
# Run unit tests (once implemented)
npm test

# Run integration tests
npm run test:integration

# Run all tests
npm run test:all
```

## Code Structure

```
/
├── DESIGN.md              # Architecture and design documentation
├── template.yaml          # AWS SAM template (to be created)
├── functions/
│   ├── initiate-upload/   # Lambda: Generate presigned URLs
│   │   ├── index.js
│   │   ├── package.json
│   │   └── tests/
│   └── process-completion/ # Lambda: Handle S3 events
│       ├── index.js
│       ├── package.json
│       └── tests/
├── events/                 # Sample event payloads for testing
└── tests/                  # Integration tests
```

## Key Design Decisions

1. **Presigned URLs over Direct Lambda Upload**: Eliminates Lambda's 6MB payload limit and reduces costs
2. **HTTP API over REST API**: 70% cost savings with similar functionality
3. **DynamoDB for Metadata**: Track upload state and enable querying by user
4. **S3 Event Triggers**: Decouple upload completion from processing

## AWS Resource Naming Convention

- S3 Bucket: `doclets-uploads-{env}-{account-id}`
- DynamoDB Table: `doclets-uploads-{env}`
- Lambda Functions: `doclets-{function-name}-{env}`
- API Gateway: `doclets-api-{env}`

## Security

- Presigned URLs expire in 15 minutes
- File type validation (whitelist: pdf, docx, txt, png, jpg)
- File size limits enforced in presigned URL policy
- S3 bucket has public access blocked
- API Gateway requires authentication (API Key/Cognito/IAM)
