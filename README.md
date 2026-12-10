# HRMS Digital Onboarding System

A serverless employee onboarding workflow on AWS, defined with the AWS CDK in TypeScript.

## How it works

A Step Functions state machine moves each new hire through five stages:

1. Document collection
2. IT provisioning
3. Policy sign-off
4. Manager introduction
5. Day 1 ready

The stack (`lib/onboarding-stack.ts`) creates a DynamoDB table, an S3 bucket for documents, a Cognito user pool, an SNS topic for HR notifications, the Lambda functions, a REST API, and S3 + CloudFront for the web portals.

## API

| Method | Path | Cognito auth |
| --- | --- | --- |
| POST | `/onboarding` | No |
| GET | `/onboarding` | Yes |
| GET | `/onboarding/{employee_id}/progress` | No |
| POST | `/onboarding/{employee_id}/complete-stage` | Yes |
| POST | `/documents/upload-url` | No |

## Layout

| Folder | Contents |
| --- | --- |
| `bin/`, `lib/` | CDK app and stack |
| `src/lambdas/` | Lambda handlers |
| `src/step-functions/` | State machine definition |
| `frontend/`, `portals/` | Vite + React portals |
| `local-dev-portals/` | Standalone HTML versions of the portals |

## Getting started

```bash
npm install
npm run cdk synth
npm run cdk deploy
```

To run a portal locally:

```bash
cd portals/hr-admin
npm install
npm run dev
```

## Before using this for real

The stack is set up as a demo: data resources are destroyed with the stack, CORS allows any origin, and the notification email addresses are placeholders.
