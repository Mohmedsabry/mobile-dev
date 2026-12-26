# Cloud Platforms and Kubernetes Basics

> **Status:** ✅ Written in full · **Time:** ~7 hours · **Prerequisites:** file 02 (Docker), Phase 11 (a backend to deploy)

## Why it matters

Your backend must run somewhere reliable, secure and affordable. The cloud gives you managed
building blocks (databases, secrets, queues, load balancers), so a small team can run a
production system. Kubernetes is the industry's standard container orchestrator. Even if you
never operate a cluster, you'll read manifests, debug pods, and talk with platform teams.

**This file's opinionated path for MedicaLab:**
1. **Cloud Run + Cloud SQL** (serverless containers, minimal operations).
2. **Terraform** to describe it.
3. **Kubernetes locally** to learn the concepts.

---

## 1. Cloud models

| Model | You manage | Provider manages | Examples |
|---|---|---|---|
| **IaaS** | OS, runtime, app, scaling, patches | hardware, network, virtualization | Compute Engine VMs, EC2, Azure VMs, DigitalOcean droplets |
| **CaaS / managed Kubernetes** | containers, manifests, some node configuration | control plane, nodes (Autopilot) | GKE, EKS, AKS |
| **Serverless containers (PaaS-like)** | the container image + configuration | servers, scaling (to zero), TLS, load balancing | **Cloud Run**, AWS App Runner / ECS Fargate, Azure Container Apps, Fly.io, Render |
| **FaaS (functions)** | function code | everything else, per invocation | Cloud Functions / Cloud Run functions, AWS Lambda, Firebase Functions |
| **BaaS** | client code + rules | backend features | Firebase (Auth, Firestore, FCM), Supabase |
| **Managed data services** | schema, queries | provisioning, backups, HA, patching | **Cloud SQL**, AlloyDB, RDS/Aurora, Memorystore, ElastiCache |

**Rule of thumb:** use the **most managed option that meets your requirements**. Operating
databases and clusters yourself costs engineering time, which is usually the scarcest resource.

### Core concepts across clouds
- **Regions and zones:** pick a region near users (for Egypt: `me-central1` Doha/Dammam,
  `me-west1` Tel Aviv, or `europe-west*`. Check data residency requirements for medical data).
  Multi-zone for high availability.
- **IAM:** identities (users, **service accounts**) + roles + resources. Apply **least privilege**:
  the API's service account can only connect to Cloud SQL and read specific secrets.
- **VPC networking:** private networks, subnets, firewall rules, private IPs for databases (no
  public DB endpoints).
- **Shared responsibility:** the provider secures the cloud. You secure what you put in it
  (configuration, IAM, data, code).

---

## 2. GCP in practice: Cloud Run + Cloud SQL + Secret Manager

```
Mobile app ─HTTPS─► Cloud Run service "medicalab-api" (autoscaled containers, min 0..max N)
                       │  service account: medicalab-api@PROJECT.iam
                       ├──► Cloud SQL (PostgreSQL, private IP, automated backups + PITR, HA option)
                       ├──► Secret Manager (JWT keys, FCM credentials) mounted as files/env
                       ├──► Memorystore (Redis/Valkey) via VPC
                       ├──► Cloud Tasks / Pub/Sub (reminders, outbox relay targets)
                       └──► Cloud Logging / Monitoring / Trace (automatic stdout logs, metrics)
Artifact Registry ◄── CI pushes images        Cloud Scheduler ──► cron HTTP endpoints
```

### Deploying (CLI version, before Terraform)

```bash
gcloud config set project medicalab-dev
gcloud services enable run.googleapis.com sqladmin.googleapis.com secretmanager.googleapis.com artifactregistry.googleapis.com

# Registry + image
gcloud artifacts repositories create medicalab --repository-format=docker --location=europe-west1
docker build -t europe-west1-docker.pkg.dev/medicalab-dev/medicalab/api:1.0.0 .
docker push europe-west1-docker.pkg.dev/medicalab-dev/medicalab/api:1.0.0

# Database
gcloud sql instances create medicalab-pg --database-version=POSTGRES_17 --region=europe-west1 \
  --tier=db-custom-1-3840 --storage-auto-increase --backup-start-time=01:00 --enable-point-in-time-recovery
gcloud sql databases create medicalab --instance=medicalab-pg
gcloud sql users create medicalab_app --instance=medicalab-pg --password="$(openssl rand -base64 24)"

# Secrets
printf '%s' "$JWT_PRIVATE_KEY_PEM" | gcloud secrets create jwt-private-key --data-file=-

# Service account with least privilege
gcloud iam service-accounts create medicalab-api
gcloud projects add-iam-policy-binding medicalab-dev --member=serviceAccount:medicalab-api@medicalab-dev.iam.gserviceaccount.com --role=roles/cloudsql.client
gcloud secrets add-iam-policy-binding jwt-private-key --member=serviceAccount:medicalab-api@medicalab-dev.iam.gserviceaccount.com --role=roles/secretmanager.secretAccessor

# Deploy
gcloud run deploy medicalab-api \
  --image=europe-west1-docker.pkg.dev/medicalab-dev/medicalab/api:1.0.0 \
  --region=europe-west1 --service-account=medicalab-api@medicalab-dev.iam.gserviceaccount.com \
  --add-cloudsql-instances=medicalab-dev:europe-west1:medicalab-pg \
  --set-env-vars=DB_URL=jdbc:postgresql:///medicalab?cloudSqlInstance=medicalab-dev:europe-west1:medicalab-pg\&socketFactory=com.google.cloud.sql.postgres.SocketFactory \
  --set-secrets=JWT_PRIVATE_KEY=jwt-private-key:latest,DB_PASSWORD=db-password:latest \
  --cpu=1 --memory=1Gi --min-instances=1 --max-instances=10 --concurrency=80 \
  --allow-unauthenticated            # public API (your app does auth); internal services: --no-allow-unauthenticated
```

### Cloud Run concepts
- **Revisions:** every deploy creates an immutable revision. You can **split traffic** (canary:
  10% to the new revision) and roll back instantly.
- **Concurrency:** requests per container instance (default 80). JVM apps handle many concurrent
  requests well.
- **Cold starts:** scaling from 0 starts a container. JVM startup + Ktor takes ~1–3 s. Mitigate
  with:
  - `min-instances=1` for production (costs a little),
  - **startup CPU boost**,
  - smaller jars, CDS/AppCDS, or GraalVM native.
- **Container contract:** listen on `$PORT`, be stateless, handle SIGTERM (10 s grace by
  default), write logs to stdout (JSON lines become structured logs).
- **Connection limits:** max instances × pool size must stay under Cloud SQL's connection limit
  (Phase 11, file 04).
- **Jobs:** Cloud Run **jobs** run containers to completion (migrations, batch tasks).

**AWS equivalents:**
- Cloud Run → App Runner / ECS Fargate,
- Cloud SQL → RDS,
- Secret Manager → Secrets Manager,
- Pub/Sub → SNS/SQS,
- Artifact Registry → ECR,
- Cloud Logging → CloudWatch.

The concepts transfer.

---

## 3. Infrastructure as Code with Terraform

**Why IaC:**
- reproducible environments (dev, staging and prod from the same code),
- review infrastructure changes in PRs,
- no "someone clicked something in the console in 2024",
- disaster recovery (recreate everything).

```hcl
# versions.tf
terraform {
  required_version = ">= 1.9"
  required_providers { google = { source = "hashicorp/google", version = "~> 6.0" } }
  backend "gcs" { bucket = "medicalab-tfstate", prefix = "env/dev" }   # remote state + locking
}
provider "google" { project = var.project_id, region = var.region }

# variables.tf
variable "project_id" { type = string }
variable "region"     { type = string, default = "europe-west1" }
variable "env"        { type = string }                              # dev | staging | prod
variable "image"      { type = string }                              # set by CI per release

# main.tf
resource "google_service_account" "api" {
  account_id   = "medicalab-api-${var.env}"
  display_name = "MedicaLab API (${var.env})"
}

resource "google_sql_database_instance" "pg" {
  name             = "medicalab-pg-${var.env}"
  database_version = "POSTGRES_17"
  region           = var.region
  deletion_protection = var.env == "prod"
  settings {
    tier              = var.env == "prod" ? "db-custom-2-7680" : "db-f1-micro"
    availability_type = var.env == "prod" ? "REGIONAL" : "ZONAL"     # HA only in prod
    backup_configuration {
      enabled                        = true
      point_in_time_recovery_enabled = true
    }
    ip_configuration { ipv4_enabled = false, private_network = google_compute_network.vpc.id }
  }
}

resource "google_secret_manager_secret" "jwt_key" {
  secret_id = "jwt-private-key-${var.env}"
  replication { auto {} }
}
resource "google_secret_manager_secret_iam_member" "api_reads_jwt" {
  secret_id = google_secret_manager_secret.jwt_key.id
  role      = "roles/secretmanager.secretAccessor"
  member    = "serviceAccount:${google_service_account.api.email}"
}

resource "google_cloud_run_v2_service" "api" {
  name     = "medicalab-api-${var.env}"
  location = var.region
  template {
    service_account = google_service_account.api.email
    scaling { min_instance_count = var.env == "prod" ? 1 : 0, max_instance_count = 10 }
    containers {
      image = var.image
      resources { limits = { cpu = "1", memory = "1Gi" } }
      env {
        name = "JWT_PRIVATE_KEY"
        value_source { secret_key_ref { secret = google_secret_manager_secret.jwt_key.secret_id, version = "latest" } }
      }
      volume_mounts { name = "cloudsql", mount_path = "/cloudsql" }
    }
    volumes {
      name = "cloudsql"
      cloud_sql_instance { instances = [google_sql_database_instance.pg.connection_name] }
    }
  }
}

output "api_url" { value = google_cloud_run_v2_service.api.uri }
```

```bash
terraform init                       # download providers, configure backend
terraform fmt && terraform validate
terraform plan -var-file=dev.tfvars -out=plan.tfplan    # what WILL change — review this in PRs
terraform apply plan.tfplan
terraform destroy -var-file=dev.tfvars                  # dev only!
```

**Key concepts:**
- **State:** Terraform tracks real resources in a state file. Store it **remotely with locking**
  (a GCS/S3 bucket), never in git (it can contain secrets), and restrict access to it.
- **Plan/apply:** always review the plan. CI runs `plan` on PRs and `apply` on merge (Atlantis,
  Terraform Cloud/HCP, or GitHub Actions).
- **Modules:** reusable components (`modules/cloud-run-service`). Use **environments** via
  separate state per env plus tfvars, or a directory per env.
- **Drift:** someone changes things in the console, and `plan` shows differences. Fix it by
  importing or reverting.
- **OpenTofu** is the open-source Terraform fork (after the 2023 license change), drop-in
  compatible. **Pulumi** lets you write IaC in TypeScript, Python, Go, or Kotlin/Java.
- **Secrets values:** create the secret containers with Terraform, but add secret **values**
  outside it (CI or manually), or they end up in state.

---

## 4. Kubernetes concepts

Kubernetes (K8s) runs containers across a cluster of machines and continuously **reconciles
actual state with desired state** (declared in YAML).

```
Cluster
├── Control plane: API server, etcd (state), scheduler, controller manager
└── Nodes (VMs): kubelet, container runtime (containerd), kube-proxy
       └── Pods (1+ containers sharing network/storage; the smallest deployable unit; ephemeral)
```

| Object | Purpose |
|---|---|
| **Pod** | one or more containers with a shared IP. Ephemeral. Don't create pods directly |
| **Deployment** | manages a ReplicaSet of identical pods: replicas, **rolling updates**, rollbacks |
| **Service** | a stable virtual IP + DNS name (`medicalab-api.default.svc`) that load-balances to pods matching labels. Types: ClusterIP (internal), NodePort, LoadBalancer |
| **Ingress / Gateway API** | HTTP routing from outside (host and path rules, TLS) via an ingress controller (NGINX, Traefik, GKE) |
| **ConfigMap** | non-secret configuration as env vars or files |
| **Secret** | sensitive configuration (base64-encoded, **not encrypted by default**: enable etcd encryption, or use External Secrets / Secret Manager CSI) |
| **Namespace** | logical isolation (dev, staging, team-a) |
| **StatefulSet** | stable identities and storage (databases: but prefer managed DBs) |
| **Job / CronJob** | run to completion / on a schedule (migrations, nightly no-show marking) |
| **HPA** | Horizontal Pod Autoscaler (scale on CPU or custom metrics) |
| **PersistentVolume(Claim)** | durable storage for pods |

### Manifests for MedicaLab

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: medicalab-api, labels: { app: medicalab-api } }
spec:
  replicas: 2
  selector: { matchLabels: { app: medicalab-api } }
  strategy: { type: RollingUpdate, rollingUpdate: { maxUnavailable: 0, maxSurge: 1 } }   # zero-downtime
  template:
    metadata: { labels: { app: medicalab-api } }
    spec:
      securityContext: { runAsNonRoot: true }
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          image: medicalab-api:1.0.0
          ports: [{ containerPort: 8080 }]
          envFrom:
            - configMapRef: { name: medicalab-config }
            - secretRef: { name: medicalab-secrets }
          resources:
            requests: { cpu: "250m", memory: "512Mi" }     # used for scheduling
            limits:   { memory: "768Mi" }                  # exceed → OOMKilled (137)
          readinessProbe:                                   # gets traffic only when ready (DB reachable)
            httpGet: { path: /health/ready, port: 8080 }
            periodSeconds: 5
          livenessProbe:                                    # restarted if stuck (keep it cheap; don't check DB here)
            httpGet: { path: /health/live, port: 8080 }
            initialDelaySeconds: 20
          startupProbe:                                     # protects slow JVM startup from liveness kills
            httpGet: { path: /health/live, port: 8080 }
            failureThreshold: 30
            periodSeconds: 2
---
apiVersion: v1
kind: Service
metadata: { name: medicalab-api }
spec:
  selector: { app: medicalab-api }
  ports: [{ port: 80, targetPort: 8080 }]
---
apiVersion: v1
kind: ConfigMap
metadata: { name: medicalab-config }
data:
  DB_URL: jdbc:postgresql://postgres:5432/medicalab
  LOG_FORMAT: json
```

```bash
kind create cluster --name medicalab            # local cluster in Docker (or: minikube start)
kind load docker-image medicalab-api:1.0.0 --name medicalab
kubectl create secret generic medicalab-secrets --from-literal=DB_PASSWORD=dev --from-literal=JWT_SECRET=dev
kubectl apply -f k8s/
kubectl get pods -w; kubectl get deploy,svc
kubectl describe pod <pod>                       # events: image pull errors, probe failures, OOMKilled
kubectl logs -f deploy/medicalab-api
kubectl port-forward svc/medicalab-api 8080:80
kubectl rollout status deploy/medicalab-api; kubectl rollout undo deploy/medicalab-api
kubectl exec -it <pod> -- sh
```

### Common pod problems
- `ImagePullBackOff`: wrong image name or tag, or missing registry credentials.
- `CrashLoopBackOff`: the app exits on start (read `kubectl logs --previous`).
- `OOMKilled`: the memory limit is too low, or the JVM settings are wrong.
- Pending: no node has enough requested resources.
- Readiness failing: the app is alive, but its dependencies aren't reachable.

**Tooling:**
- **Helm** (packaged charts with templating),
- **Kustomize** (overlays per environment, built into kubectl),
- **Argo CD / Flux** (GitOps: the cluster syncs from git),
- **k9s** (a terminal UI).

### Do you need Kubernetes?
For MedicaLab at a small-to-medium scale, **no**: Cloud Run or a PaaS is simpler and cheaper to
operate. Kubernetes pays off with many services, platform teams, special workloads, multi-cloud or
on-prem requirements, or organizations that already run it. **Learn the concepts. Adopt it only
for a reason.**

---

## 5. Cost awareness and environments

### Environments
| Env | Purpose | Data | Scale |
|---|---|---|---|
| **local** | development | fake/seeded (compose) | — |
| **dev** | integration of merged work, early testing | fake | minimal (scale to zero, smallest DB tier) |
| **staging** | production-like pre-release testing, QA, release candidates of the mobile app | **anonymized or synthetic, never real patient data** | close to production configuration |
| **prod** | real users | real (protected, audited) | HA, backups, monitoring |

- **The same artifact** (image digest) promotes dev → staging → prod. Only configuration differs.
- Separate **projects/accounts per environment** (blast-radius isolation, separate IAM and
  billing).
- Mobile builds point to environments via build types or flavors (Phase 9) and never ship staging
  URLs in production builds.

### Cost
- **Budgets and alerts** (for example, alert at 50/90/100% of the monthly budget). Set them on day
  one.
- **Main cost drivers:**
  - always-on compute (min instances, VMs, GKE nodes),
  - **managed databases** (often the biggest line),
  - **egress** (data leaving the cloud: images to phones → use a CDN),
  - logging volume (verbose logs cost money!),
  - NAT gateways and load balancers.
- **Savings:**
  - scale dev to zero,
  - stop dev DBs at night,
  - right-size instances (look at actual usage),
  - committed-use discounts for steady production load,
  - log sampling and retention policies,
  - lifecycle rules on buckets (old backups → archive class).
- **Tag/label everything** (`env`, `service`, `team`) for cost allocation.
- **Free tiers** are good for learning (Cloud Run's free tier is generous. Cloud SQL is not free:
  delete experiments, or use a small instance and stop it when idle).

---

## Pitfalls

1. Click-ops infrastructure that nobody can reproduce.
2. Terraform state in git, or a local state shared by email.
3. Overly broad IAM roles (`Editor`/`Owner` for service accounts).
4. Public database IPs. Secrets as plain env vars in console screenshots.
5. Cloud Run max instances × pool size exceeding database connections.
6. Liveness probes that check the database (cascading restarts during DB blips).
7. No memory limits/requests in K8s, or limits below the JVM's needs.
8. Real patient data in staging.
9. No budget alerts. Forgotten resources running for months.
10. Adopting Kubernetes for a single small service.

---

## Interview questions

1. IaaS vs PaaS vs serverless vs FaaS: trade-offs for a small team?
2. How would you deploy a containerized API with a Postgres database on GCP (or AWS)?
3. What causes cold starts on Cloud Run/Lambda and how do you mitigate them?
4. Why Infrastructure as Code? What is Terraform state, and why must it be remote and locked?
5. Pod vs Deployment vs Service vs Ingress?
6. Readiness vs liveness vs startup probes?
7. How does a rolling update achieve zero downtime?
8. How do you structure environments and promote releases?
9. What are the main cloud cost drivers, and how do you control them?

---

## Exercises

1. **Cloud Run + Cloud SQL.** Deploy the MedicaLab image to Cloud Run with Cloud SQL (private or
   connector), Secret Manager secrets, and a least-privilege service account. Run Flyway
   migrations as a Cloud Run job. Do a canary deploy (10% traffic) and a rollback.
2. **Terraform.** Describe the same deployment in Terraform with a remote state bucket, `dev` and
   `prod` tfvars, and outputs. Destroy and recreate dev from scratch to prove reproducibility.
3. **Local Kubernetes.** Run MedicaLab on kind/minikube with a Deployment (2 replicas, probes,
   resources), Service, ConfigMap and Secret. Trigger a rolling update and watch zero-downtime
   with a load loop (`while true; do curl …; done`). Cause and diagnose an OOMKilled and a
   CrashLoopBackOff.
4. **Cost review.** Set a budget alert. List every resource in your dev project with its estimated
   monthly cost (Pricing Calculator), and write three cost-saving actions.

---

## Resources (with what you'll learn there)

### Official documentation
- **Cloud Run docs**: https://cloud.google.com/run/docs
  - The container contract, revisions and traffic splitting, concurrency, min instances, startup
    CPU boost, jobs, and connecting to Cloud SQL.
- **Connect from Cloud Run to Cloud SQL**: https://cloud.google.com/sql/docs/postgres/connect-run
  - Unix socket connector, Java socket factory, private IP, and connection limits.
- **Secret Manager**: https://cloud.google.com/secret-manager/docs
  - Versions, IAM, mounting secrets in Cloud Run as env vars or volumes.
- **Google Cloud Architecture Framework**: https://cloud.google.com/architecture/framework and **AWS Well-Architected**: https://aws.amazon.com/architecture/well-architected/
  - Pillars: operational excellence, security, reliability, cost, and performance.
- **Terraform tutorials (GCP)**: https://developer.hashicorp.com/terraform/tutorials/gcp-get-started and **Google provider docs**: https://registry.terraform.io/providers/hashicorp/google/latest/docs
  - Getting started, state, variables, modules, and every GCP resource with examples.
- **OpenTofu docs**: https://opentofu.org/docs/
  - The open-source Terraform-compatible alternative.
- **Kubernetes docs: Concepts and Tutorials**: https://kubernetes.io/docs/concepts/ and https://kubernetes.io/docs/tutorials/
  - Pods, workloads, services and networking, configuration, probes, and the interactive basics
    tutorial.
- **kind**: https://kind.sigs.k8s.io/ and **minikube**: https://minikube.sigs.k8s.io/
  - Local clusters for learning and CI.

### Books
- **Kubernetes Up & Running, 3rd ed.** (Burns, Beda, Hightower, Evenson)
  - Core objects and patterns by K8s co-creators. The best first Kubernetes book.
- **Terraform: Up & Running, 3rd ed.** (Yevgeniy Brikman)
  - State management, modules, testing infrastructure, environments, and team workflows.
- **Cloud FinOps, 2nd ed.** (J.R. Storment, Mike Fuller)
  - Cost visibility, allocation, and optimization practices.

### Articles and talks (search by exact title)
- **"Kubernetes the Hard Way"**, Kelsey Hightower: https://github.com/kelseyhightower/kubernetes-the-hard-way
  - Bootstrapping a cluster manually to understand every component (optional, deep).
- **"Kubernetes best practices"** series, Google Cloud (Sandeep Dinesh, YouTube)
  - Namespaces, health checks, resource requests/limits, and termination. Short and clear.
- **"Cloud Run: what no one tells you about"** / **"3 ways to optimize Cloud Run response times"**, Google Cloud blog
  - Cold starts, concurrency, and min instances in practice.
- **"You probably don't need Kubernetes"** / **"Kubernetes is a red flag signalling premature optimisation"**, various engineering blogs
  - The counter-argument: when simpler platforms are the better choice.
- **"The Twelve-Factor App"**: https://12factor.net/
  - Config, backing services, build/release/run, processes, port binding, and disposability: the
    contract cloud platforms expect.

---

## Checklist

- [ ] I can compare cloud models and choose for a use case
- [ ] MedicaLab runs on Cloud Run with Cloud SQL and Secret Manager
- [ ] The deployment is reproducible with Terraform (remote state)
- [ ] I ran it on local Kubernetes and debugged pod failures
- [ ] I set budgets and understand my cost drivers

## My notes

_Write your 5-line summary here after finishing the file._
