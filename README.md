# Media Processing Infrastructure: AWS & GCP (Terraform)

**The same queue-driven media-processing backend (web frontend, API, five background workers, a job queue, a database and object storage) designed twice in Terraform: once on AWS serverless containers, once on Google Cloud, so the cloud choice is a business decision, not a rewrite.**

[![CI](https://github.com/samiselim/media-processing-infra-aws-gcp-terraform/actions/workflows/ci.yml/badge.svg)](https://github.com/samiselim/media-processing-infra-aws-gcp-terraform/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

```mermaid
flowchart TB
    subgraph AWS["AWS: aws/"]
        direction LR
        cf[CloudFront] --> alb[Application Load Balancer]
        apigw[API Gateway<br/>HTTP proxy] --> alb
        alb --> ecsfe[ECS Fargate<br/>frontend]
        alb --> ecsapi[ECS Fargate<br/>api]
        sqs[[SQS job queue]] --> w["ECS Fargate workers<br/>media · transcription · ai · image · trim"]
        w --> s3[(S3)]
        ecsapi --> rds[(RDS PostgreSQL)]
        cw[CloudWatch alarm<br/>queue empty] -->|scale in to 0| w
    end

    subgraph GCP["GCP: gcp/"]
        direction LR
        glb[HTTP Load Balancer<br/>serverless NEG] --> crfe[Cloud Run<br/>frontend]
        crapi[Cloud Run<br/>api]
        ps[[Pub/Sub topic + subscription]] --> cw2["Cloud Run workers<br/>media · transcription · ai · image · trim"]
        cw2 --> gcs[(Cloud Storage)]
        crapi --> sql[(Cloud SQL PostgreSQL)]
        sm[Secret Manager<br/>DB password] -.-> crapi
        mon[Cloud Monitoring<br/>Pub/Sub backlog alert] -.-> ps
    end
```

![Validation demo](docs/demo.gif)

## Problem

Media workloads (transcoding, transcription, AI tagging, thumbnails, trimming) are bursty: there's nothing to do for hours, then thousands of jobs arrive at once. Running fixed servers for that wastes money. This design separates the user-facing services from queue-fed workers that can scale to zero, and expresses the whole platform as code on both major clouds.

## Architecture

| Concern | AWS (`aws/`) | GCP (`gcp/`) |
|---|---|---|
| Network | VPC (`terraform-aws-modules/vpc` 5.1.1), public + private subnets in 2 AZs, NAT gateway | Custom VPC + private subnet |
| Containers | ECS Fargate cluster: 7 services / task definitions, CloudWatch log group each | 7 Cloud Run services (frontend + api: min 1 / max 10 instances) |
| Edge | CloudFront → ALB (IP targets); API Gateway (HTTP proxy) → API | Global HTTP load balancer → serverless NEG → frontend |
| Jobs | SQS queue | Pub/Sub topic + worker subscription |
| Database | RDS PostgreSQL + subnet group | Cloud SQL PostgreSQL; password in Secret Manager |
| Storage | S3 buckets | Cloud Storage bucket |
| Scaling / ops | App Auto Scaling targets (0–5 tasks) for workers + **scale-in to zero when the SQS queue is empty** (CloudWatch alarm → step policy) | Knative min/max scale annotations; **alert when the Pub/Sub backlog grows** |
| Identity | ECS task execution role | Service-account IAM bindings (Cloud SQL client, storage, Pub/Sub) |

> The container images are deliberately placeholders (`nginxdemos/hello`, `httpbin`, `busybox`, `alpine`, `python:3.9-slim`): this repo is the **platform**. Real service images plug in through `terraform.tfvars`.

## Tech stack

Terraform · AWS (VPC, ECS Fargate, ALB, CloudFront, API Gateway v2, SQS, RDS, S3, CloudWatch, Application Auto Scaling, IAM) · GCP (Cloud Run, Cloud SQL, Pub/Sub, Cloud Load Balancing, Cloud Storage, Secret Manager, Cloud Monitoring, IAM)

## How it works

The infrastructure is wired for this flow. The placeholder images don't implement the application logic yet.

1. Users reach the frontend through the CDN / load balancer. The API is exposed through API Gateway (AWS) or Cloud Run (GCP).
2. The API writes job metadata to PostgreSQL and publishes a job to the queue (SQS / Pub/Sub).
3. Workers consume jobs and write results to object storage (S3 / GCS).
4. When the queue is empty, AWS workers scale back to zero tasks. On GCP, a growing backlog raises a monitoring alert.

## Quickstart

**Validate locally (verified, no cloud credentials needed):**

```bash
git clone https://github.com/samiselim/media-processing-infra-aws-gcp-terraform && cd media-processing-infra-aws-gcp-terraform
terraform -chdir=aws init -backend=false && terraform -chdir=aws validate
terraform -chdir=gcp init -backend=false && terraform -chdir=gcp validate
```

**Deploy** (untested in this refresh, because it needs your own account):

```bash
# AWS
cd aws && export TF_VAR_db_password='<strong-password>' && terraform init && terraform apply

# GCP (uses Application Default Credentials)
gcloud auth application-default login
cd gcp && export TF_VAR_db_password='<strong-password>' && terraform init && terraform apply -var project_id=<your-project>
```

See [`aws/README.md`](aws/README.md) and [`gcp/README.md`](gcp/README.md) for per-cloud details.

## Engineering decisions

- **Queue between API and workers:** uploads return immediately, and bursts are absorbed by the queue instead of overloading the API.
- **Serverless containers on both clouds (Fargate / Cloud Run):** no nodes to patch, and you pay per task/request, which suits spiky media workloads.
- **Scale-to-zero workers:** idle cost for the five worker types is close to nothing.
- **One logical architecture, two providers:** the table above maps every component one-to-one, which makes cost and portability comparisons concrete.
- **Secrets out of code:** DB passwords are `sensitive` variables (`TF_VAR_db_password`). GCP stores it in Secret Manager, and the provider uses Application Default Credentials instead of a key file.

## What I'd improve next

- Add the **scale-out** half on AWS (step/target-tracking policy on queue depth). Only scale-in exists today.
- Use Pub/Sub push subscriptions or Cloud Run Jobs so GCP workers are truly event-driven, not just alerted.
- Remote state (S3 + locking / GCS) and a CI `terraform plan` per cloud with OIDC / Workload Identity Federation.
- HTTPS everywhere (ACM / Google-managed certificates) and WAF / Cloud Armor in front of the edge.

<!-- TODO(sami): one-line origin note (e.g. "Built as a technical assessment for …") if relevant. -->

## License

[MIT](LICENSE)
