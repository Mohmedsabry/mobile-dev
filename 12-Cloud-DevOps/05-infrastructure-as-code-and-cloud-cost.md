# Infrastructure as Code and Cloud Cost (Terraform and FinOps)

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–04 of this phase, Phase 9 file 02 (CI/CD), Phase 8 file 08 (supply chain)

## Why it matters

Clicking around a cloud console works for one server. It fails when you need a staging copy of
production, when someone changes a setting nobody remembers, or when you need to rebuild after an
incident. **Infrastructure as Code (IaC)** describes servers, databases, networks and permissions in
versioned files that go through code review, like application code.

The second half is **cost**. Cloud bills grow quietly: a forgotten database, a NAT gateway, logs kept
forever, a GPU left running. Engineers who understand cost make better architecture decisions and
are trusted with production. That's a senior skill.

---

## 1. IaC concepts

| Concept | Meaning |
|---|---|
| **Declarative** | you describe the desired end state; the tool works out the steps (Terraform, CloudFormation, Kubernetes YAML) |
| **Imperative** | you write the steps (shell scripts, some SDK scripts) |
| **State** | the tool's record of what it created, mapping code to real resources |
| **Plan / diff** | a preview of what will change before anything changes |
| **Drift** | the real infrastructure differs from the code (someone clicked in the console) |
| **Immutable infrastructure** | replace servers/containers instead of patching them in place |
| **Idempotent** | applying the same code twice changes nothing the second time |

**Tools:**
- **Terraform** (HashiCorp, BSL license since 2023) and **OpenTofu** (the open-source fork under the
  Linux Foundation): cloud-agnostic, HCL language, huge provider ecosystem. The most common choice.
- **Pulumi:** IaC in real languages (TypeScript, Python, Go, Kotlin via Java/JVM SDK).
- **AWS CloudFormation / CDK**, **Azure Bicep**, **Google Cloud Deployment Manager / Config
  Connector:** cloud-specific.
- **Ansible:** configuration management (installing packages on servers). Less needed with
  containers.

---

## 2. Terraform basics

```hcl
# main.tf: a managed PostgreSQL database and a container service for the MedicaLab backend
terraform {
  required_version = ">= 1.6"
  required_providers {
    google = { source = "hashicorp/google", version = "~> 6.0" }   # pin provider versions
  }
  backend "gcs" {                         # remote state, shared by the team, with locking
    bucket = "medicalab-tfstate"
    prefix = "prod"
  }
}

provider "google" {
  project = var.project_id
  region  = var.region                    # e.g. "europe-west1" — data residency matters for medical data
}

variable "project_id" { type = string }
variable "region"     { type = string }
variable "env"        { type = string }   # "staging" | "prod"

resource "google_sql_database_instance" "main" {
  name             = "medicalab-${var.env}"
  database_version = "POSTGRES_16"
  settings {
    tier              = var.env == "prod" ? "db-custom-2-7680" : "db-f1-micro"   # smaller in staging
    availability_type = var.env == "prod" ? "REGIONAL" : "ZONAL"
    backup_configuration { enabled = true, point_in_time_recovery_enabled = true }
    ip_configuration { ipv4_enabled = false, private_network = google_compute_network.vpc.id }
  }
  deletion_protection = var.env == "prod"
}

resource "google_cloud_run_v2_service" "api" {
  name     = "medicalab-api-${var.env}"
  location = var.region
  template {
    containers { image = var.api_image }
    scaling { min_instance_count = var.env == "prod" ? 1 : 0, max_instance_count = 10 }   # scale to zero in staging
  }
  labels = { env = var.env, team = "backend", service = "api" }    # labels → cost reports per team/service
}

output "api_url" { value = google_cloud_run_v2_service.api.uri }
```

```bash
terraform init                      # download providers, connect to the remote state
terraform fmt -check && terraform validate
terraform plan -out=plan.tfplan     # review the diff
terraform apply plan.tfplan         # apply exactly what was reviewed
```

- **Modules** package reusable infrastructure (`module "api" { source = "./modules/cloud-run-service" }`).
- **Environments:** separate state per environment (separate directories or workspaces with
  separate backends). Separate cloud **projects/accounts** for prod and staging are even better
  (blast radius and permissions).
- **`terraform import`** / import blocks bring existing hand-made resources under code.
- **Secrets:** never in `.tf` files or state in plain text if you can avoid it. Use a secrets manager
  (GCP Secret Manager, AWS Secrets Manager, Vault) and reference them. **The state file can contain
  secrets**, so lock down the state bucket (encryption, access, versioning).

---

## 3. IaC in CI/CD (GitOps)

```
PR opened → fmt/validate/tflint/checkov → terraform plan → plan posted as a PR comment
          → review + approval → merge → terraform apply (same plan) → drift detection nightly
```

- **Atlantis**, **Terraform Cloud/HCP**, **Spacelift**, **env0**, or a plain GitHub Actions workflow
  with OIDC.
- **OIDC federation** (GitHub Actions → AWS/GCP) gives short-lived credentials. No long-lived cloud
  keys in CI secrets (Phase 8 file 08).
- **Policy as code:** `checkov`, `tfsec`/Trivy, or **OPA / Conftest** rules ("no public buckets", "all
  databases encrypted", "every resource has `team` and `env` labels").
- **Kubernetes:** Argo CD / Flux sync cluster state from Git (GitOps). Helm/Kustomize for manifests
  (file 03).
- **Drift detection:** run `terraform plan` on a schedule, and alert if it shows changes nobody made
  in code.

---

## 4. Cloud cost basics (FinOps)

**FinOps** is the practice of making cloud spending visible, owned by teams, and optimized, with
engineering, finance and product working together. Its cycle: **Inform → Optimize → Operate**.

### Where the money usually goes

| Cost driver | Common surprise | Fix |
|---|---|---|
| **Compute** (VMs, containers, functions) | oversized instances, always-on staging | right-size, autoscale, scale to zero, schedules for non-prod |
| **Managed databases** | the biggest fixed cost; HA replicas everywhere | smaller non-prod tiers, reserved/committed capacity for prod |
| **Data transfer (egress)** | cross-region and internet egress, NAT gateway processing fees | keep traffic in one region/zone, CDN for downloads, private endpoints |
| **Storage** | old snapshots, unattached disks, logs and backups kept forever | lifecycle rules, retention policies, cheaper storage classes |
| **Logging and observability** | ingesting every debug log line | sample, drop noisy logs, shorter retention (file 04) |
| **AI / GPU** | idle GPU instances, unbounded LLM API usage | autoscaling, quotas, caching, budgets per feature |

### Pricing models
- **On-demand:** flexible, most expensive.
- **Committed use / reserved instances / savings plans:** 1–3 year commitments for large discounts on
  steady workloads (prod databases, baseline compute).
- **Spot / preemptible:** very cheap, can be stopped at any time. Good for batch jobs and CI runners,
  not for the primary database.
- **Serverless** (Cloud Run, Lambda): pay per request. Cheap at low traffic, can get expensive at
  constant high traffic. Do the math.

### Practices
- **Tag/label everything** (`env`, `team`, `service`, `feature`) and enforce it with policy as code.
  Untagged cost is unowned cost.
- **Budgets and alerts** per project/account (for example 50%, 90%, 100% of the monthly budget) and
  **anomaly detection** (AWS Cost Anomaly Detection, GCP budget alerts).
- **Unit economics:** cost per active doctor, per booking, per 1,000 API requests. A rising total bill
  is fine if the cost per booking falls.
- **Showback/chargeback:** each team sees its own costs.
- **Cost in design reviews:** estimate monthly cost for new architecture (calculators, **Infracost**
  in Terraform PRs shows the cost diff of each change).
- **Clean up:** scheduled jobs or tools to find idle resources (unattached disks, old snapshots,
  unused IPs, idle load balancers).

---

## 5. Mobile-specific cost angles

- **Firebase** (Phase 16): Firestore reads/writes, Cloud Functions invocations and Storage egress can
  spike with a bad listener or a loop in the app. Set budgets and watch per-feature usage.
- **Push, SMS and OTP:** SMS for phone verification is expensive and a fraud target (SMS pumping,
  Phase 8 file 09). Rate-limit and monitor per country.
- **Media:** serve images through a CDN, in the right size and format (WebP/AVIF). Don't download
  full-size photos to phones.
- **Client bugs cost server money:** a retry loop without backoff in one app version can multiply
  API traffic. Server-side rate limits and remote kill switches (Phase 9 file 03) protect the bill.

---

## Pitfalls

- Hand-made production resources nobody can recreate.
- Local Terraform state, or state with secrets in an unprotected bucket.
- Unpinned provider versions (surprise changes on `init`).
- `terraform apply` from laptops with admin credentials instead of reviewed CI pipelines.
- Prod and staging in the same account/project with shared permissions.
- No labels, no budgets, no alerts (cost surprises at the end of the month).
- Optimizing cents of compute while egress, logs or a NAT gateway cost hundreds.
- Committing to 3-year reservations for a workload that might change.

---

## Interview questions

1. What is infrastructure as code, and what problems does it solve?
2. What is Terraform state, why must it be remote and locked, and why is it sensitive?
3. How would you structure Terraform for staging and production?
4. How do you run IaC safely in CI/CD?
5. What are the biggest cloud cost drivers, and how do you control them?
6. On-demand vs committed vs spot: when do you use each?
7. What are unit economics in cloud cost, and why do they matter?

---

## Exercises

1. **Terraform the backend.** Write Terraform for the MedicaLab backend (container service, managed
   PostgreSQL, secret, bucket) with remote state and staging/prod variables. Destroy and recreate
   staging from scratch.
2. **CI pipeline.** Add a GitHub Actions workflow: fmt, validate, tflint, checkov, plan as a PR
   comment, and apply on merge with OIDC credentials.
3. **Policy.** Write one policy (checkov or OPA) that fails PRs without `env`/`team` labels or with a
   public bucket.
4. **Cost estimate.** Use the cloud pricing calculator (or Infracost) to estimate MedicaLab's monthly
   cost for 100, 1,000 and 10,000 doctors. Write down the top 3 cost drivers.
5. **Budgets.** Create a budget with alerts on your cloud account, and a weekly script or report
   that lists idle resources.

---

## Resources (with what you'll learn there)

### Official documentation
- **Terraform tutorials (Get Started)**: https://developer.hashicorp.com/terraform/tutorials
  - Providers, resources, variables, state, modules and workflows, step by step.
- **OpenTofu documentation**: https://opentofu.org/docs/
  - The open-source Terraform fork; compatible concepts and the licensing background.
- **Terraform: State and backends**: https://developer.hashicorp.com/terraform/language/state
  - Why state exists, remote backends, locking and sensitive data in state.
- **Google Cloud / AWS: Terraform best practices**: https://cloud.google.com/docs/terraform/best-practices-for-terraform and https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/
  - Project structure, modules, environments and security from the cloud providers.
- **GitHub Actions: OpenID Connect with cloud providers**: https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect
  - Keyless, short-lived cloud credentials in CI.
- **FinOps Foundation: FinOps framework**: https://www.finops.org/framework/
  - Principles, phases (Inform, Optimize, Operate), capabilities and personas.
- **AWS Well-Architected: Cost Optimization pillar** and **Google Cloud Architecture Framework: Cost optimization**: https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html and https://cloud.google.com/architecture/framework/cost-optimization
  - Cost-aware design practices from the providers.

### Tools, books and articles (search by exact title)
- **Infracost**: https://www.infracost.io/
  - Cost estimates and cost diffs for Terraform in pull requests.
- **checkov** (github.com/bridgecrewio/checkov) and **Trivy** (IaC scanning)
  - Static analysis of IaC for security and compliance problems.
- **"Terraform: Up & Running"** (Yevgeniy Brikman, book)
  - The practical guide to Terraform: state, modules, testing, team workflows.
- **"Cloud FinOps"** (J.R. Storment and Mike Fuller, O'Reilly)
  - The FinOps practice in depth, written by the FinOps Foundation founders.
- **"The Frugal Architect"** (Werner Vogels, thefrugalarchitect.com)
  - Seven laws for cost-aware architecture from Amazon's CTO.

---

## Checklist

- [ ] I can explain IaC concepts: declarative, state, plan, drift, immutability
- [ ] I can write Terraform with remote state, modules, pinned providers and separate environments
- [ ] I run IaC through CI with plans in PRs, OIDC credentials and policy checks
- [ ] I know the main cloud cost drivers and pricing models
- [ ] I use labels, budgets, alerts and unit economics to manage cost
- [ ] I consider cost in architecture and mobile feature decisions

## My notes

_Write your 5-line summary here after finishing the file._
