# Gridmora — proposed AWS architecture

Gridmora is designed on AWS to ingest high-frequency meter data, run time-series models at network scale and keep each operator's network data private.

## Request flow

1. Meters
2. AWS IoT Core
3. Kinesis
4. Timestream
5. SageMaker AI
6. DynamoDB
7. Engineer review
8. Bedrock summary

## Services

### AWS IoT Core

**Role:** Connect meters and sensors

Securely connects smart meters, data concentrators and mini-grid controllers, authenticating each device and routing readings into the pipeline.

### Amazon Kinesis

**Role:** Stream readings

Buffers and streams high-frequency readings so anomalies are scored within minutes of arrival.

### Amazon Timestream

**Role:** Store recent time series

Holds recent readings in a time-series store for fast queries on load profiles, balances and trends.

### Amazon SageMaker AI

**Role:** Train and host anomaly models

Trains per-asset normal-behaviour models and classifiers using inspection outcomes as labels, evaluating each version before deployment.

### Amazon S3

**Role:** Long-term network history

Stores historical readings, outage logs and maintenance records encrypted at rest, partitioned per operator.

### Amazon DynamoDB

**Role:** Keep priorities and outcomes

Stores ranked priorities, evidence, engineer decisions and inspection outcomes for the workspace.

### Amazon Bedrock

**Role:** Draft network summaries

Drafts plain-language performance summaries for managers and agencies from confirmed data, edited by an engineer.

## Principles

- **Network data stays private** — Each operator's data is isolated in its chosen AWS region.
- **Outcomes train the model** — What crews find on site improves the next ranking.
- **Built for data gaps** — Confidence drops visibly when readings are missing.

## Safeguards

- **Engineers decide** — Gridmora ranks priorities. Engineers decide where crews go and what action is taken.
- **Anomalies are not proof** — An abnormal pattern can have many causes. Gridmora never labels a customer as stealing power.
- **Evidence attached** — Each priority shows the readings and comparisons behind it.
- **Secure by design** — Device authentication, encryption and role-based access throughout.

## MVP scope

We start with a handful of feeders or mini-grid sites. Gridmora joins their meter, feeder and outage data, ranks inspection priorities, and your engineers record what crews find — so we can measure hit rate against your current approach.

- Meter, feeder and outage data import
- Energy balance by transformer
- Abnormal pattern detection
- Ranked inspection list with evidence
- Inspection outcome capture
