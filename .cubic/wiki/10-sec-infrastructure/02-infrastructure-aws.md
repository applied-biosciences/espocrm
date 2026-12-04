---
title: "AWS Deployment Prep"
wiki_page_id: "infrastructure-aws"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [infrastructure/terraform/main.tf](infrastructure/terraform/main.tf)
- [scripts/aws/deploy-amd64.sh](scripts/aws/deploy-amd64.sh)
- [infrastructure/terraform/README.md](infrastructure/terraform/README.md)
- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# AWS Deployment Prep

AWS Deployment Prep encompasses the infrastructure configuration and scripting required to transition NuriVoyage from a local Docker-based environment to an AWS-hosted environment. It establishes an immutable foundation using Terraform for resource provisioning and Bash scripts for application delivery to EC2 instances.

This module provides the repeatable `eu-north-1` provisioning foundation, least-privilege IAM roles, and secure S3-based release management. While the foundation is provisioned in the current development stage, actual AWS deployment remains gated behind production readiness checks. Sources: [infrastructure/terraform/README.md](infrastructure/terraform/README.md), [README.md:468-472](README.md#L468-L472), [CHANGELOG.md:31-35](CHANGELOG.md#L31-L35)

## Infrastructure Architecture

The AWS environment utilizes a "Foundation First" approach, isolating resource provisioning from application deployment. Terraform manages the core regional resources in `eu-north-1`, including Elastic Container Registry (ECR), S3 buckets for backups and releases, and EC2 application hosts.

### Infrastructure Components

| Component | Description | Configuration |
| :--- | :--- | :--- |
| **ECR Repository** | Stores immutable Docker images for the NuriVoyage application. | `image_tag_mutability = "IMMUTABLE"`, Scan on push enabled. |
| **S3 Release Bucket** | Versioned, encrypted bucket for application release archives and backups. | Private access, AES256 encryption, 90-day non-current version expiration. |
| **EC2 Host** | x86_64 instance running Amazon Linux 2023 with Docker. | Managed via SSM; no default inbound public IP access. |
| **IAM Instance Profile** | Provides the EC2 instance with least-privilege access to ECR and S3. | Access limited to `releases/*` and `backups/*` prefixes. |

Sources: [infrastructure/terraform/main.tf:13-108](infrastructure/terraform/main.tf#L13-L108), [infrastructure/terraform/README.md:3-5](infrastructure/terraform/README.md#L3-L5)

### Resource Relationship Diagram

The following diagram illustrates the connectivity and access flow between the provisioned AWS resources.

```mermaid
flowchart TD
    subgraph AWS_Project [AWS Project: eu-north-1]
        ECR[ECR Repository]
        S3[S3 Release/Backup Bucket]
        subgraph EC2_Instance [EC2 Application Host]
            DOCKER[Docker Runtime]
            SSM[SSM Agent]
        end
        IAM[IAM Instance Profile]
    end

    IAM -- "ReadOnly" --> ECR
    IAM -- "Get Release / Put Backup" --> S3
    SSM -- "Management Channel" --> EC2_Instance
    DOCKER -- "Pull Image" --> ECR
```

Sources: [infrastructure/terraform/main.tf:65-108](infrastructure/terraform/main.tf#L65-L108), [infrastructure/terraform/README.md:3-5](infrastructure/terraform/README.md#L3-L5)

## Deployment Logic

The deployment process follows a specific sequence: building the amd64 image, pushing to ECR, archiving custom application code, and triggering an update on the target EC2 instance via AWS Systems Manager (SSM).

### Deployment Flow

The `deploy-amd64.sh` script executes the following logic:
1. **Verification**: Validates that the region is `eu-north-1` and required environment variables (ECR, S3, Instance ID) are set.
2. **Build**: Uses `docker buildx` to create a `linux/amd64` image using the `infrastructure/aws/Dockerfile`.
3. **Push**: Pushes the tagged image to the regional ECR registry.
4. **Archive**: Packages `custom/`, `client/custom/`, and deployment scripts into a `.tgz` archive.
5. **Upload**: Transfers the archive to the S3 bucket using AES256 server-side encryption.
6. **Remote Execution**: Sends an `AWS-RunShellScript` command via SSM to the EC2 host to pull the image and extract the archive.

Sources: [scripts/aws/deploy-amd64.sh:22-75](scripts/aws/deploy-amd64.sh#L22-L75)

### Deployment Sequence Diagram

```mermaid
sequenceDiagram
    participant Dev as Developer Machine
    participant ECR as AWS ECR
    participant S3 as AWS S3
    participant SSM as AWS Systems Manager
    participant EC2 as EC2 Host

    Dev->>ECR: Docker Login & Push (amd64)
    Dev->>S3: Upload release archive (.tgz)
    Dev->>SSM: Send-Command (Update Script)
    SSM->>EC2: Execute update commands
    activate EC2
    EC2->>ECR: Docker Pull latest image
    EC2->>S3: Download release archive
    EC2->>EC2: Extract archive to /opt/nurivoyage
    deactivate EC2
    EC2-->>Dev: Command Status / ID
```

Sources: [scripts/aws/deploy-amd64.sh:45-79](scripts/aws/deploy-amd64.sh#L45-L79)

## Configuration and Security

Security is maintained through IAM policies, network isolation, and encryption. Long-lived AWS secret keys are explicitly prohibited in the environment; developers must use `aws login` or profile-based credentials. Sources: [scripts/aws/deploy-amd64.sh:26-27](scripts/aws/deploy-amd64.sh#L26-L27), [AGENTS.md:16](AGENTS.md#L16)

### Network and Ingress

The EC2 host is provisioned without default inbound rules. Access for web traffic is only enabled if the `allowed_ingress_cidr_blocks` variable is populated with an approved HTTPS edge or office network. Administrative access is performed exclusively through AWS Systems Manager (SSM), removing the need for open SSH ports. Sources: [infrastructure/terraform/main.tf:112-140](infrastructure/terraform/main.tf#L112-L140), [infrastructure/terraform/README.md:7-9](infrastructure/terraform/README.md#L7-L9)

### IAM Permissions for EC2

The instance profile for the application server includes the following policies:
*  **AmazonSSMManagedInstanceCore**: Enables management via SSM.
*  **AmazonEC2ContainerRegistryReadOnly**: Allows the instance to pull images from ECR.
*  **Custom S3 Policy**:
  *  `s3:GetObject` on `releases/*`.
  *  `s3:PutObject` on `backups/*`.
  *  `s3:ListBucket` limited to the above prefixes.

Sources: [infrastructure/terraform/main.tf:77-106](infrastructure/terraform/main.tf#L77-L106)

### Terraform Variables

| Variable | Description |
| :--- | :--- |
| `environment` | Deployment environment name (e.g., prod, stage). |
| `vpc_id` | The ID of the VPC where the instance will be created. |
| `subnet_id` | The specific subnet for the EC2 host. |
| `ami_id` | The Amazon Linux 2023 AMI ID. |
| `allowed_ingress_cidr_blocks` | List of IP ranges permitted to access port 80/443. |

Sources: [infrastructure/terraform/main.tf:5-156](infrastructure/terraform/main.tf#L5-L156), [infrastructure/terraform/README.md:14-17](infrastructure/terraform/README.md#L14-L17)

## Conclusion

AWS Deployment Prep provides the standardized infrastructure and automation necessary for NuriVoyage's cloud hosting. By utilizing Terraform for regional resource definition in `eu-north-1` and SSM for agentless instance management, the project ensures a secure, repeatable, and least-privilege deployment path. Actual transition to production is gated by the Stage 19 production readiness verification. Sources: [README.md:468-472](README.md#L468-L472), [infrastructure/terraform/README.md:1-12](infrastructure/terraform/README.md#L1-L12)
