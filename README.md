# WaferIQ: Semiconductor Lot-Yield Analysis on AWS Serverless

WaferIQ is a web application for semiconductor quality data. It ingests lot-level and ATE-style test results, computes final-test yield, compares each lot against a historical baseline, flags yield excursions, and tracks the resulting quality investigation through hypothesis, corrective action, verification and closure.

| | |
|---|---|
| **Context** | Team course project (cloud computing), VIT Chennai |
| **Completed** | October 2026 |
| **Team** | Team project, 3 students |
| **Contribution** | Joint team effort: all three members worked together across the backend, front end and AWS deployment. |
| **Stack** | Python 3 (quality engine, AWS Lambda), React 19 + Vite, Amazon API Gateway, Lambda, DynamoDB, S3, Cognito, SNS, CloudWatch, Amplify/CloudFront, Amazon Bedrock |

## Source code

Full source: the team's shared repository **[semiconductor-traceability](https://github.com/sanINFj/semiconductor-traceability)**. This page summarises the engineering.

## Architecture

```mermaid
flowchart LR
    U[Browser<br/>React + Vite] -->|Cognito sign-in| C[Amazon Cognito]
    U -->|POST /analyze<br/>PUT /preferences| G[API Gateway]
    G --> L[Lambda<br/>SemiconductorQualityAnalyzer]
    L --> Q[quality_engine<br/>lot, metrics, anomaly, investigation]
    L --> D[(DynamoDB<br/>analysis records)]
    L --> S[(S3<br/>reports)]
    L -.optional.-> B[Bedrock<br/>investigation summary]
    L -.optional.-> N[SNS alerts]
    L --> W[CloudWatch logs]
```

## Quality engine (`backend/quality_engine`)

| Module | Responsibility |
|---|---|
| `lot.py` | `ManufacturingLot` data model with validation, failed-die count and final-test yield |
| `quality_metrics.py` | Yield = passing dies / tested dies, with input checks |
| `anomaly_detector.py` | Flags a lot when its yield falls below the **median** of historical lot yields by at least a configurable number of percentage points. Using the median means one bad lot cannot drag the baseline down |
| `investigation.py` | `QualityInvestigation` state machine: open → hypothesis + evidence → corrective action → verification (with recurrence check) → close |

The React front end provides a lot explorer, a lot comparator, a wafer-map view, a defect Pareto chart, a yield gauge and an investigation (8D-style) report view.

## Verification

- **Unit tests.** The backend suite has **23 tests, all passing**. It was re-run in December 2026 with Python 3.9 using `python3 -m unittest backend.tests.test_anomaly_detector backend.tests.test_quality_metrics backend.tests.test_investigation`.
- **Deployment evidence.** The original project report includes console evidence of:
  - the API routes and the API Gateway → Lambda integration
  - Lambda analysis logs
  - S3 objects
  - the Cognito sign-up flow
- **Bedrock not confirmed.** The report notes that Bedrock invocation should be counted as demonstrated only when a matching invocation record is captured.

## Relevance

This connects semiconductor test and yield concepts (die-level pass/fail, lot yield, excursion detection, corrective-action tracking) with practical cloud software engineering.

## Limitations

- **Synthetic data.** Sample lots and ATE files are synthetic, not production fab data.
- **Simple detection.** Anomaly detection uses a single statistical rule (a median-baseline drop), not a learned model.
- **Front end untested.** There is no automated front-end test suite.
- **Cloud resources.** These were provisioned in the team's AWS account and may not stay live.

## Team

Team project by three students, VIT Chennai. Joint team effort: all three members worked together across the backend, front end and AWS deployment.
