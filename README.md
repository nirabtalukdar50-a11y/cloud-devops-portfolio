# cloud-devops-portfolio
AWS &amp; DevOps projects — highly-available infrastructure, secure private messaging, and CI/CD automation using EC2, RDS, Terraform, Jenkins, Docker, and Kubernetes.
# Cloud & DevOps Portfolio — Nirab Talukdar

AWS Cloud Support Engineer with hands-on projects covering highly-available infrastructure, secure private networking, and CI/CD automation. Each project below includes an architecture diagram, the tools used, and what it demonstrates.

**Contact:** nirabtalukdar50@gmail.com | [LinkedIn](https://www.linkedin.com/in/nirab-talukdar-608032214) | Bengaluru, India

---

## 1. AWS Highly Available Web Application Deployment

Multi-tier web application deployed on AWS with load balancing, auto scaling, and a managed database layer.

```mermaid
flowchart TB
    User([User Traffic]) --> R53[Route 53<br/>DNS]
    R53 --> ALB[Application Load Balancer]
    subgraph VPC["VPC"]
        subgraph AZ1["Availability Zone 1"]
            EC2A[EC2 Instance A]
        end
        subgraph AZ2["Availability Zone 2"]
            EC2B[EC2 Instance B]
        end
        ALB --> EC2A
        ALB --> EC2B
        EC2A --> RDS[(RDS Database)]
        EC2B --> RDS
    end
    ASG[Auto Scaling Group<br/>min. 2 instances] -.manages.-> EC2A
    ASG -.manages.-> EC2B
    CW[CloudWatch<br/>Monitoring] -.monitors.-> EC2A
    CW -.monitors.-> EC2B
    CW -.monitors.-> ALB
```

**Tech stack:** EC2, RDS, Application Load Balancer, Auto Scaling, VPC, Route 53, CloudWatch

**What it demonstrates:**
- Designed a multi-tier architecture separating application and database layers
- Configured a custom VPC with subnets, security groups, and routing rules for secure inter-layer communication
- Implemented Auto Scaling (minimum 2 EC2 instances) to maintain high availability under variable load
- Set up Route 53 DNS routing and CloudWatch monitoring for infrastructure visibility

---

## 2. Secure SNS Messaging in a Private VPC Environment

Private, secure messaging pipeline using Amazon SNS, isolated from public internet access and provisioned entirely as code.

```mermaid
flowchart LR
    subgraph VPC["Private VPC (via CloudFormation)"]
        EC2[EC2 Workload] -->|Publish Message| SNS[Amazon SNS Topic]
        SNS -->|Notify| SUB1[Subscriber 1]
        SNS -->|Notify| SUB2[Subscriber 2]
    end
    CFN[AWS CloudFormation] -.provisions.-> VPC
```

**Tech stack:** Amazon SNS, AWS CloudFormation, EC2, VPC Networking & Security

**What it demonstrates:**
- Provisioned a private VPC using CloudFormation for repeatable, version-controlled infrastructure
- Configured SNS for secure messaging isolated from public internet access
- Enabled EC2-hosted workloads to publish messages privately within the VPC
- Applied AWS networking and security best practices for private connectivity

---

## 3. CI/CD Pipeline Implementation with Jenkins, Git & Docker

End-to-end CI/CD pipeline automating build, test, and deployment stages triggered on code commits.

```mermaid
flowchart LR
    DEV[Developer] -->|git push| GIT[Git Repository<br/>master / develop branches]
    GIT -->|Webhook Trigger| JENKINS[Jenkins Pipeline]
    subgraph Pipeline["Jenkins Pipeline Stages"]
        BUILD[Build] --> TEST[Test] --> DEPLOY[Deploy]
    end
    JENKINS --> Pipeline
    BUILD -->|Docker Build| IMG[Docker Image]
    DEPLOY -->|Push| REG[Container Registry]
```

**Tech stack:** Jenkins, Git, GitHub, Docker, CI/CD Pipelines

**What it demonstrates:**
- Implemented a Git branching workflow (master/develop) for structured source control
- Built a multi-stage Jenkins pipeline with dedicated build, test, and production deployment jobs
- Containerized the application with Docker and integrated automated image builds into the CI/CD workflow

---

## 4. Container Deployment & Infrastructure Automation

Containerized application deployment to Kubernetes, with infrastructure provisioned and configured entirely as code.

```mermaid
flowchart TB
    GIT[Git Repo] -->|Trigger| JENKINS[Jenkins]
    JENKINS -->|Build Image| DOCKER[Docker Image]
    TF[Terraform] -.provisions.-> INFRA[AWS Infrastructure]
    ANSIBLE[Ansible] -.configures.-> INFRA
    DOCKER -->|Deploy| K8S[Kubernetes Cluster]
    subgraph K8S_Cluster["Kubernetes Cluster"]
        POD1[Pod Replica 1]
        POD2[Pod Replica 2]
        POD3[Pod Replica 3]
        SVC[NodePort Service] --> POD1
        SVC --> POD2
        SVC --> POD3
    end
    K8S --> K8S_Cluster
```

**Tech stack:** Jenkins, Docker, Kubernetes, Terraform, Ansible

**What it demonstrates:**
- Provisioned AWS infrastructure as code using Terraform
- Automated server configuration using Ansible playbooks
- Deployed containerized workloads to Kubernetes with multiple replicas, exposed via NodePort service
- Automated the full build → deploy → scale workflow using Jenkins integrated with Docker and Kubernetes

---

## Skills Summary

| Category | Tools |
|---|---|
| **Cloud Platform** | AWS (EC2, VPC, IAM, S3, RDS, ALB, Auto Scaling, Route 53, CloudWatch, SNS, CloudFormation) |
| **Containers & Orchestration** | Docker, Docker Swarm, Kubernetes |
| **CI/CD & IaC** | Jenkins, Git, Terraform, Ansible |
| **Linux & Scripting** | Linux, Shell Scripting, Python, Apache, MySQL |
