# SmarTimis: serverless version

A civic issue-reporting platform for Timișoara, running on AWS Lambda behind Amazon API Gateway.

Other versions: [microservices](https://github.com/elenamoglan/SmartTimisMicroservices)

## Architecture

```mermaid
flowchart LR
  U[Browser] --> FE[S3 static website: React]
  U --> GW[Amazon API Gateway]
  GW --> L[AWS Lambda: Express app]
  L --> DB[(Amazon RDS for PostgreSQL)]
  L --> S3[(S3: uploaded images)]
```

The Express app is wrapped with `serverless-http`. For the thesis, Lambda reached the database through RDS Proxy.

**Infrastructure as code:** `backend/serverless.yml` (Serverless Framework, with CloudFormation resources) defines the functions, API routes, IAM permissions and both S3 buckets. It does not create the database or RDS Proxy.

**Stack:** React, Vite, Tailwind CSS, Leaflet, Node.js 20, Express, PostgreSQL, JWT

## Features

- Citizens report urban problems with a title, description, photo and map location
- Administrators view and filter reports, update their status and export PDF summaries
- Notifications when a report's status changes, and likes on reports

## Deploy

You need Node.js 20, the Serverless Framework, AWS credentials and a PostgreSQL database on RDS.

1. Set `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` and `JWT_SECRET` as environment variables. Never commit them.
2. Create the tables by starting the backend once against the database (`npm install`, then `npm start` in `backend/`, then stop it).
3. Deploy the API: `serverless deploy` in `backend/`. Note the API Gateway URL it prints.
4. Build the frontend with that URL, then deploy again to upload it:

```bash
cd frontend
npm install
VITE_API_URL=<api-url> npm run build
cd ../backend
serverless deploy
```

The stack creates publicly readable buckets for the website and uploaded images.

## Results

SmarTimis was built three times with the same features, data model and API contract: monolithic, microservices and serverless. This is the subject of my bachelor's thesis at the West University of Timișoara (2026).

k6, median of 10 runs. At 5,000 users most requests failed in every variant, so response times at that level are not compared here.

| Virtual users | Metric | Monolithic | Microservices | Serverless |
|---|---|---|---|---|
| 100 | Avg response time | 132 ms | 141 ms | 172 ms |
| 500 | Avg response time | 1,520 ms | 816 ms | 259 ms |
| 1,000 | Avg response time | 2,677 ms | 1,993 ms | 532 ms |
| 1,000 | Error rate | 2.32% | 0.08% | 0.00% |
| 5,000 | Error rate | 86.16% | 82.16% | 68.00% |

Cost per 1,000 requests:

| Monolithic | Microservices | Serverless |
|---|---|---|
| $0.00157 | $0.00108 | $0.01085 |

**Read with care:** each variant ran as a single deployment with no horizontal scaling; load came from a local workstation over the internet; the serverless variant used a much larger database (db.r6g.2xlarge, against db.t3.small for the other two); and its 5,000-user results varied widely because of the Lambda concurrency limit.
