> 📎 **Project Name :** Smart Inventory Management System
>
> 📌 **Project Overview:** A containerized microservices inventory platform that tracks stock levels, triggers automated low-stock alerts, and runs on AWS through an automated DevOps workflow using Terraform, Ansible, Jenkins CI/CD, Kubernetes (K3s), Nginx, Prometheus, and Grafana.
>
> 👥 **Team Members:** Omar Mohamed Abdelkader · Khaled Yousry Hassan · Ahmed Reda Ahmed · Yousef Ahmed Sayed · Mustafa Muhammad Abdulhammed
>
> 🎓 **Instructor:** Mohamed Rahim
>
> ⚒️ **Technologies Used:** Docker · Docker Compose · Kubernetes (K3s + HPA) · Jenkins · Terraform · Ansible · AWS (EC2, VPC, S3) · Nginx · Traefik · Prometheus · Grafana · Node Exporter · cAdvisor · Git & GitHub · FastAPI · PostgreSQL 17 · React (TypeScript)
>
> 🎯 **Project Objectives:** Automate cloud infrastructure provisioning and server configuration, containerize all microservices, deliver zero-touch updates via CI/CD with post-deploy verification, expose the dashboard securely behind Nginx, and monitor service health and metrics in real time.
>
> 📦 **Project Scope :** Includes the inventory API (`server`), low-stock polling worker (`alert-service`), React/Nginx web dashboard (`client`), PostgreSQL 17 database with persistent storage, AWS Terraform IaC, Ansible server provisioning, Jenkins CI/CD pipeline, K3s manifests with HPA autoscaling, and Prometheus/Grafana system & container observability.
>
> 📅 **Project Plan (5 Weeks):**
> * **Week 1:** Base inventory app (`client`, `server`) and complete containerization with `alert-service`, Nginx, PostgreSQL, and `docker-compose.yml`.
> * **Week 2:** Added Prometheus `/metrics` endpoints (`server`, `alert-service`), Node Exporter, Grafana dashboard provisioning, visual low-stock alerts, and `.env` configuration.
> * **Week 3:** Added AWS infrastructure with Terraform (VPC, EC2, Security Group, S3), initial Ansible server playbook, and initial `Jenkinsfile`.
> * **Week 4:** Integrated Jenkins into Ansible/Terraform, built Kubernetes (`k8s/`) manifests, moved to free-tier EC2 deployment, fixed PostgreSQL startup/URL encoding, and added Grafana dashboard in K3s.
> * **Week 5:** Repo cleanup (`.env`, `.dockerignore`), dashboard readability updates, live CI/CD demo, port/localhost security hardening, 30s K8s `curl` verification, and final documentation.
>
> 🔗 **Project Link:** https://github.com/Omar-Barin/depi_grad_project

---

## System Architecture (DevOps Overview)

```mermaid
flowchart LR
    Dev["Developer"] -->|1. Provision| TF["Terraform (AWS VPC, EC2, S3)"]
    Dev -->|2. Configure| ANS["Ansible (UFW, Docker, K3s, Jenkins)"]
    Dev -->|3. git push| GH["GitHub"]

    GH -->|Webhook :8080| J["Jenkins (EC2)"]
    J -->|Build & Push| DH["Docker Hub"]
    J -->|kubectl apply + 30s curl check| K3S

    subgraph EC2["AWS EC2 (Ubuntu 24.04 · m7i-flex.large)"]
        J
        subgraph K3S["K3s Kubernetes Cluster"]
            TR["Traefik Ingress (:80)"] --> CL["Nginx Client x2..4 (:80)"]
            CL -->|/api/| SV["Server API x2..5 (:8000)"]
            CL -->|/alerts/| AL["Alert Service (:8001)"]
            AL -->|Poll every 15s| SV
            SV --> PG["PostgreSQL 17 (2Gi PVC)"]
            PR["Prometheus (:9090)"] -->|Scrape /metrics| SV
            PR -->|Scrape /metrics| AL
            PR -->|System Metrics| NE["Node Exporter (:9100)"]
            PR -->|Container Metrics| CA["cAdvisor (:8080)"]
            GR["Grafana (:3001)"] --> PR
        end
    end

    User["User / Browser"] -->|HTTP :80| TR
```

### Key Design Decisions (Simple & Easy to Defend)
* **Single Entry Point via Nginx (`:80`):** Users never connect directly to backend (`8000`), alert (`8001`), or database (`5432`) ports. Traefik routes `/` to Nginx (`client`), which serves the UI and internally proxies `/api/` and `/alerts/` to `ClusterIP` services.
* **Container `--host 0.0.0.0` + Restricted Ports:** Containers bind `0.0.0.0` internally so Nginx, Prometheus, and Kubernetes probes can reach them across pods, while AWS Security Groups, UFW, and `127.0.0.1` Compose bindings block outside access to backend/DB ports.
* **K3s + Native Jenkins on `m7i-flex.large`:** Lightweight Kubernetes (K3s) keeps resource overhead low on one free-tier-eligible EC2 instance, while Jenkins runs directly on the host with Docker and `kubectl` access for straightforward builds without DinD overhead.
* **Automated 30s Smoke Verification:** After rolling out to Kubernetes, Jenkins waits 30 seconds and runs `curl` against `/`, `/api/health`, `/api/products`, and `/alerts/health` so broken builds fail immediately.

---

## What the User Sees

* **Inventory Dashboard (`http://<EC2_IP>`):** Product table (add/edit/delete), KPI summary cards, and an auto-refreshing Low-Stock Alert Banner (`WARNING <= 10`, `CRITICAL = 0`).
* **Grafana (`http://<EC2_IP>:3001`):** Three auto-provisioned dashboards — **Smart Inventory - System & Service Metrics** (app uptime, req/s, p95 latency), **Node Exporter Full (`#1860`)** (EC2 host CPU, RAM, disk, network), and **cAdvisor (`#25823`)** (per-container CPU, memory, and runtime stats).
* **Prometheus (`http://<EC2_IP>:9090`):** Live `/metrics` targets, alert rules (`ServiceDown`, `HighNodeCPU`, `LowNodeMemory`, `LowDiskSpace`), and PromQL explorer.
* **Jenkins (`http://<EC2_IP>:8080`):** Build pipeline stages, logs, and deployment verification status.

---

## What Happens When a Developer Pushes Code

1. Developer pushes to `main` -> GitHub triggers `http://<EC2_IP>:8080/github-webhook/`.
2. **Checkout:** Jenkins pulls the latest code.
3. **Lint & Syntax Check:** Runs Python `py_compile` (`python:3.11-slim`) and React `npm ci && npm run lint` (`node:20-alpine`).
4. **Build & Push:** Builds `inventory-server`, `inventory-alert`, and `inventory-client`, tags each with `${BUILD_NUMBER}` + `latest`, and pushes to Docker Hub.
5. **Deploy to Kubernetes:** Injects `.env` via `envsubst` into `k8s/*.yaml`, runs `kubectl apply`, and waits for rollouts (`postgres`, `server`, `alert-service`, `client`, `grafana`).
6. **Verify Deployment:** Sleeps 30 seconds and validates HTTP 200 responses with `curl -fsS`.

---

## Prerequisites

* **Local Tools:** Git, AWS CLI v2 (configured), Terraform (`>= 1.5.0`), Ansible *(use WSL2 on Windows)*, SSH client, and *(optional for local runs)* Docker + Docker Compose.
* **Accounts:** AWS (with an EC2 `.pem` Key Pair in `eu-north-1`), Docker Hub, GitHub.
* **Cloud Server Specs (created by Terraform):** AWS EC2 `m7i-flex.large` (2 vCPU, 8 GiB RAM, 30 GB `gp3`), Ubuntu 24.04 LTS, custom VPC (`10.0.0.0/16`), encrypted/versioned S3 bucket, and open ports `22`, `80`, `8080`, `9090`, `3001`.

---

## How to Deploy & Use

### 1. Configure Environment
```bash
git clone https://github.com/Omar-Barin/depi_grad_project.git
cd depi_grad_project
cp .env.example .env
# Edit .env with your POSTGRES_PASSWORD, GRAFANA_ADMIN_PASSWORD, and DOCKERHUB_USER
```

### 2. Provision Infrastructure (Terraform)
```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
# Set key_name, unique s3_bucket_name, and optionally ssh_cidr ("<YOUR_IP>/32")
terraform init
terraform plan
terraform apply
# Note the printed ec2_public_ip
```

### 3. Configure Server (Ansible)
```bash
cd ../ansible
chmod 400 ./your-keypair.pem
# Put <EC2_PUBLIC_IP> and ./your-keypair.pem in hosts.ini
ansible-playbook playbook.yml
# Copy the printed Jenkins Initial Admin Password
```
*(Ansible configures UFW, Docker, K3s, Java 21, and Jenkins.)*

### 4. Configure Jenkins & Run the Pipeline
1. Open `http://<EC2_PUBLIC_IP>:8080`, unlock with the initial password, and install suggested plugins.
2. Add credentials in **Manage Jenkins -> Credentials**:
   * `dockerhub-creds` (*Username with password*)
   * `inventory-env` (*Secret file* -> upload your `.env`)
3. Create a **Pipeline** job from SCM (`Git`, branch `*/main`, script path `Jenkinsfile`) with **GitHub hook trigger for GITScm polling** enabled.
4. In GitHub **Settings -> Webhooks**, add `http://<EC2_PUBLIC_IP>:8080/github-webhook/` (`application/json`, push events).
5. Run **Build Now** (or push a commit), then open `http://<EC2_PUBLIC_IP>`.

### Optional: Run Locally with Docker Compose
```bash
docker compose up --build -d    # Dashboard: http://localhost:3000 | Grafana: :3001 | Prometheus: :9090
docker compose down             # Stop local containers
```

### Cleanup AWS Resources
```bash
cd terraform && terraform destroy
```
