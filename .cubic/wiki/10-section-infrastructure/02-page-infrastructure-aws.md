---
title: "AWS Deployment Preparation"
wiki_page_id: "page-infrastructure-aws"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [infrastructure/terraform/main.tf](infrastructure/terraform/main.tf)
- [scripts/aws/deploy-amd64.sh](scripts/aws/deploy-amd64.sh)
- [scripts/nurivoyage/production-check.py](scripts/nurivoyage/production-check.py)
- [infrastructure/terraform/README.md](infrastructure/terraform/README.md)
- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# AWS Deployment Preparation

AWS Deployment Preparation defines the infrastructure foundation and release processes required to move NuriVoyage from local development to a production-ready environment on AWS. This system leverages Terraform for infrastructure as code (IaC) and shell scripts for automated image building and deployment to Amazon EC2 and S3.

The scope of this preparation covers the creation of an immutable Elastic Container Registry (ECR), a versioned S3 bucket for releases and backups, and a least-privilege IAM environment for the application host. All regional resources are pinned to the `eu-north-1` region to comply with specific project constraints.
Sources: [infrastructure/terraform/README.md:3-5](infrastructure/terraform/README.md#L3-L5), [AGENTS.md:43-44](AGENTS.md#L43-L44), [README.md:167-169](README.md#L167-L169)

## Infrastructure Foundation

The infrastructure is provisioned using Terraform and focuses on creating a secure, repeatable environment in `eu-north-1`.

### Core Components
*  **Elastic Container Registry (ECR):** Stores Docker images for the NuriVoyage application. It uses immutable tags and AES256 encryption. A lifecycle policy retains only the 20 newest release images.
*  **Amazon S3:** A private, versioned, and encrypted bucket stores application release archives and database backups. Public access is explicitly blocked at the bucket level.
*  **Amazon EC2:** An x86_64 host runs the application. It is managed via AWS Systems Manager (SSM) to avoid the need for persistent SSH access.
*  **Identity and Access Management (IAM):** An EC2 instance profile grants the host read-only access to ECR and specific prefix-based access to the S3 bucket (`releases/*` for reading, `backups/*` for writing).

Sources: [infrastructure/terraform/main.tf:13-35](infrastructure/terraform/main.tf#L13-L35), [infrastructure/terraform/main.tf:40-66](infrastructure/terraform/main.tf#L40-L66), [infrastructure/terraform/main.tf:101-118](infrastructure/terraform/main.tf#L101-L118), [infrastructure/terraform/README.md:3-5](infrastructure/terraform/README.md#L3-L5)

### Network and Security
The application host is provisioned within a VPC and associated with a specific security group. By default, the host has no inbound rules until an approved HTTPS edge is provided. Outbound traffic is permitted to allow the host to pull updates and communicate with AWS services.

Sources: [infrastructure/terraform/main.tf:120-149](infrastructure/terraform/main.tf#L120-L149), [infrastructure/terraform/README.md:8-10](infrastructure/terraform/README.md#L8-L10)

```mermaid
flowchart TD
    subgraph AWS_eu-north-1
        ECR[ECR: Immutable App Images]
        S3[S3: Versioned Release/Backup Bucket]
        subgraph VPC
            EC2[EC2: NuriVoyage Host]
            SG[Security Group: Ingress Restricted]
        end
    end
    
    SSM[AWS SSM Manager] -.->|Admin Access| EC2
    EC2 -->|Pull Image| ECR
    EC2 -->|Get Release| S3
    EC2 -->|Put Backup| S3
```

*The diagram shows the relationship between core AWS components in the eu-north-1 region, highlighting how the EC2 host interacts with storage and registry services under restricted security group rules.*

## Deployment Workflow

The deployment process is orchestrated by the `deploy-amd64.sh` script, which handles building the Docker image and synchronizing the release to AWS.

### Release Steps
1.  **Image Build:** Uses `docker buildx` to create a `linux/amd64` image.
2.  **Image Push:** Authenticates with ECR and pushes the tagged image.
3.  **Archive Generation:** Creates a compressed `.tgz` archive of the application code, excluding sensitive local files like `.env` or the `.git` directory.
4.  **S3 Upload:** Transfers the archive and optional database backups to the S3 bucket using AES256 server-side encryption.
5.  **Remote Execution:** Uses `aws ssm send-command` to instruct the target EC2 instance to pull the new image, download the archive, and extract it to `/opt/nurivoyage/releases`.

Sources: [scripts/aws/deploy-amd64.sh:34-45](scripts/aws/deploy-amd64.sh#L34-L45), [scripts/aws/deploy-amd64.sh:48-64](scripts/aws/deploy-amd64.sh#L48-L64)

### Deployment Configuration
The deployment script requires specific environment variables and utilizes AWS profiles for authentication rather than long-lived secret keys.

| Variable | Description | Required |
| :--- | :--- | :--- |
| `AWS_REGION` | Must be set to `eu-north-1` | Yes |
| `AWS_PROFILE` | Named credential profile (default: `HoldMyCoffee`) | Yes |
| `ECR_REPOSITORY` | Name of the target ECR repository | Yes |
| `S3_BUCKET` | Name of the target S3 release bucket | Yes |
| `EC2_INSTANCE_ID` | The ID of the existing EC2 host | Yes |
| `IMAGE_TAG` | Version marker for the release (e.g., `v10.0.11.00`) | Yes |

Sources: [scripts/aws/deploy-amd64.sh:7-14](scripts/aws/deploy-amd64.sh#L7-L14), [scripts/aws/deploy-amd64.sh:24-27](scripts/aws/deploy-amd64.sh#L24-L27)

## Production Readiness and Guardrails

Before any AWS deployment, the project requires a set of validation checks to ensure local stability and adherence to security standards.

### Validation Checks
*  **Production Check Script:** The `scripts/nurivoyage/production-check.py` script validates that local secrets are present in `.env`, Docker images are pinned to specific SHA256 digests, and the release version markers match the codebase.
*  **Environment Restrictions:** AWS resources must not be created during Stage 1–2 development. Infrastructure code remains reserved in the `infrastructure/terraform` directory.
*  **Credential Safety:** The system strictly prohibits committing `.env` files, AWS access keys, or production secret values to the repository.

Sources: [scripts/nurivoyage/production-check.py:6-18](scripts/nurivoyage/production-check.py#L6-L18), [AGENTS.md:12](AGENTS.md#L12), [infrastructure/terraform/README.md:16-18](infrastructure/terraform/README.md#L16-L18)

### Resource Constraints (Managed AWS Experience)
When deploying within the "New AWS Experience," additional constraints apply:
*  Resources must be created only in `eu-north-1`.
*  Global resources (like CloudFront) may use `us-east-1` for WAF/Logs, but regional origins must remain in `eu-north-1`.
*  Services such as Amazon Rekognition, Textract, and App Runner are unavailable in the target region.

Sources: [AGENTS.md:43-52](AGENTS.md#L43-L52)

## Summary

AWS Deployment Preparation establishes a least-privilege infrastructure foundation using Terraform and a controlled release pipeline via shell automation. By enforcing regional pinning to `eu-north-1`, immutable image tagging, and SSM-based instance management, the system provides a secure path for NuriVoyage to transition from local development to cloud production. Deployment remains gated by mandatory production readiness checks and the requirement for explicit human approval.
Sources: [README.md:167-169](README.md#L167-L169), [scripts/nurivoyage/production-check.py:21-23](scripts/nurivoyage/production-check.py#L21-L23), [infrastructure/terraform/README.md:3-5](infrastructure/terraform/README.md#L3-L5)
