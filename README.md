# Hi, I'm Satyam Kumar Pandey 👋

**Senior AI Platform Engineer** with 14+ years of experience. I build the platforms that run AI and machine learning in production: RAG, LLM serving, MLOps and GPU infrastructure on AWS and Azure.

## What I do

- 🤖 **AI platforms:** enterprise RAG, AI agents with MCP, and LLMs on Amazon Bedrock and Azure AI Foundry behind an AI gateway
- 📈 **MLOps:** automated training, deployment, drift monitoring and retraining with MLflow, Airflow and KServe
- 🔄 **Data engineering:** ETL pipelines with Apache Airflow and medallion architecture on Databricks
- 🏗️ **Kubernetes platforms:** 90+ multi-tenant GitOps environments and 35+ clusters across EKS, AKS and RKE2
- ⚙️ **DevOps:** CI/CD with GitHub Actions, Jenkins and Argo CD, plus infrastructure with Terraform and Packer
- 🔐 **DevSecOps:** image scanning, SBOMs, Cosign signing and Kyverno policies
- 🧪 **Working on now:** a proof of concept for self-hosted LLM inference on GPU nodes with vLLM and llm-d

## Featured projects

These are personal and demo projects that show how I approach each area.

| Area | Project | What it shows |
|---|---|---|
| RAG | **[Scalable RAG architecture](https://github.com/satyam88/scalable-rag-architecture)** | Change data capture, Kafka, Qdrant hybrid search, reranking, access control and semantic caching |
| MLOps | **[Wine quality on Amazon EKS](https://github.com/satyam88/wine-quality-mlops-ci-cd-pipeline)** | MLflow, Airflow, KServe and Evidently AI, with automatic retraining when data drifts |
| Platform | **[AWS multi-tenant GitOps](https://github.com/satyam88/aws-multitenant-gitops-infrastructure)** | vCluster tenants on EKS, managed by Argo CD |
| AI agents | **[AI agents on Kubernetes](https://github.com/satyam88/kagent-project)** | kagent and MCP servers that let agents inspect a cluster |
| AI agents | **[Multi-agent invoice processing](https://github.com/satyam88/azure-foundry-multi-agent-invoice-processing)** | Microsoft Foundry agents explain problems, while fixed rules and people decide |
| DevSecOps | **[Banking DevSecOps pipeline](https://github.com/satyam88/bank-devsecops-pipeline)** | Security scans on every pull request, SBOM, image signing, approvals and rollback |

### ⚙️ DevOps and infrastructure

| Area | Project | What it shows |
|---|---|---|
| GitOps CI/CD | **[CI pipeline](https://github.com/satyam88/multibranch-ci-pipeline)** and **[CD pipeline](https://github.com/satyam88/multibranch-cd-pipeline)** | GitHub Actions builds, scans and signs the image; Argo CD deploys it to dev, pre-prod and prod from Git |
| Jenkins CI/CD | **[CI/CD on Kubernetes with Jenkins](https://github.com/satyam88/ci-cd-on-kubernetes-with-jenkins)** | Multibranch pipeline with Docker, Amazon ECR and Helm, approval before production and automatic rollback |
| Terraform | **[Terraform modules for AWS](https://github.com/satyam88/terraform-aws-modules)** | Versioned modules for VPC, EKS, Karpenter, IAM roles, EFS, Route 53 and API Gateway |
| Terraform | **[AWS infrastructure deployment](https://github.com/satyam88/aws-infrastructure-stackholder)** | Uses those modules to deploy an EKS platform to AWS, with GitHub Actions for plan and apply, OIDC sign-in and S3 state |
| Packer | **[Golden AMI for EKS worker nodes](https://github.com/satyam88/golden-ami-workernode-v1.35)** | Packer and GitHub Actions build a patched, hardened machine image |

### 🔄 Data engineering

| Project | What it shows |
|---|---|
| **[Medallion architecture on Databricks](https://github.com/satyam88/de-medallion-databricks-pipeline)** | Bronze, silver and gold layers for NYC taxi data, using PySpark, Delta tables, data quality rules, Asset Bundles and GitHub Actions |
| **[NASA to Snowflake ETL](https://github.com/satyam88/de-airflow-etl-pipelines)** | A daily Apache Airflow 3 pipeline that loads NASA Earth photo data into Snowflake without duplicates |
| **[AccuWeather to PostgreSQL ETL](https://github.com/satyam88/de-accuweather-etl-airflow)** | An hourly Apache Airflow 3 pipeline that loads current weather into PostgreSQL |

### More projects

- [Agentic RAG customer support](https://github.com/satyam88/langgraph-agentic-rag-customer-support) with LangGraph
- [Medical claims assistant](https://github.com/satyam88/aws-bedrock-multi-agent-med-claims-assistant) on Amazon Bedrock
- [IT helpdesk agents](https://github.com/satyam88/azure-foundry-multi-agent-it-helpdesk) on Microsoft Foundry

## Tools I use

| Area | Tools |
|---|---|
| AI and LLM | Amazon Bedrock, Azure AI Foundry, LiteLLM, vLLM, Qdrant, MCP, kagent |
| MLOps | MLflow, Airflow, KServe, DVC, Evidently AI |
| Data engineering | Apache Airflow, Databricks, PySpark, Delta Lake, Snowflake, PostgreSQL |
| Kubernetes | EKS, AKS, RKE2, vCluster, Helm, Istio, Karpenter, KEDA |
| Cloud, IaC and GitOps | AWS, Azure, Terraform, Packer, Argo CD |
| CI/CD | GitHub Actions, Jenkins, GitLab CI/CD, Azure DevOps |
| Security | Kyverno, HashiCorp Vault, Trivy, Cosign |
| Observability | Prometheus, Grafana, OpenTelemetry, Dynatrace |

## Certifications

- AWS Certified Solutions Architect – Associate
- Certified Kubernetes Administrator (CKA)
- Certified Kubernetes Application Developer (CKAD)
- Red Hat Certified Engineer (RHCE)
- Microsoft Certified: Azure AI Fundamentals
