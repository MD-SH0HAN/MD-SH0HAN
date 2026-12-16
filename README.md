<h1 align="center">MD Shohan</h1>
<h3 align="center">ASPIRING CLOUD &amp; DEVOPS ENGINEER</h3>
<p align="center"><strong>CLOUD INFRASTRUCTURE · INFRASTRUCTURE AS CODE · CI/CD · CONTAINERS · KUBERNETES · OBSERVABILITY</strong></p>

<p align="center">
  <a href="https://md-sh0han.github.io/PORTFOLIO/"><img src="https://img.shields.io/badge/Portfolio-Explore-0A101F?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Explore portfolio" /></a>
  &nbsp;
  <a href="https://github.com/MD-SH0HAN/PORTFOLIO"><img src="https://img.shields.io/badge/Engineering_Projects-View-181717?style=for-the-badge&logo=github&logoColor=white" alt="View engineering projects" /></a>
  &nbsp;
  <a href="mailto:mohammad.and.shohan@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Contact by email" /></a>
</p>

<p align="center">
  <a href="#about">About</a> &nbsp;·&nbsp;
  <a href="#cloud-and-devops-engineering-focus">Engineering Focus</a> &nbsp;·&nbsp;
  <a href="#featured-engineering-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#technology-toolkit">Toolkit</a> &nbsp;·&nbsp;
  <a href="#engineering-principles">Principles</a> &nbsp;·&nbsp;
  <a href="#learning-roadmap">Learning</a> &nbsp;·&nbsp;
  <a href="#connect">Connect</a>
</p>

---

## About

I'm **MD Shohan**, a **Computer Science & Engineering undergraduate at Bangladesh University**, based in Bangladesh, and building my career toward **Cloud & DevOps Engineering**.

I'm interested in designing reliable cloud foundations and improving the way software is built, delivered, deployed, and operated. My current technical focus is **AWS cloud infrastructure, Terraform, Linux and networking, CI/CD automation, containers, Kubernetes, GitOps, security, and observability**.

I learn by building, testing, and documenting practical projects. My portfolio distinguishes between locally runnable implementations, source-controlled infrastructure and deployment configurations, and services that have actually been deployed. I aim to make each project's scope, validation, and limitations clear.

- 🎯 **Career direction:** Entry-level Cloud & DevOps Engineering.
- 🎓 **Education:** BSc in Computer Science & Engineering — Bangladesh University.
- 🌏 **Location:** Bangladesh.
- ☁️ **Current cloud focus:** Amazon Web Services (AWS).
- ⚙️ **Engineering interests:** Cloud infrastructure, Infrastructure as Code, CI/CD, containers, Kubernetes, GitOps, and observability.
- 🧪 **Portfolio work:** A local observability lab, a container-image CI workflow, Terraform infrastructure foundations, and Kubernetes delivery configurations.

> **Engineering approach:** Understand the system, design the infrastructure, automate repeatable work, validate changes, secure the delivery path, observe runtime behavior, and document the results.

## Cloud and DevOps Engineering Focus

Cloud Engineering and DevOps Engineering solve connected parts of the same delivery problem. I am developing skills across both: building and managing the infrastructure that applications depend on, and creating repeatable workflows to build, release, deploy, and observe those applications.

| Engineering area | Focus and technologies represented in my work or learning path |
|---|---|
| **Cloud architecture** | AWS fundamentals, VPC design, public and private subnets, Availability Zones, IAM, and ECR |
| **Infrastructure as Code** | Terraform, infrastructure configuration, reusable and reviewable change workflows |
| **Linux and networking** | Linux administration, Bash, processes, permissions, TCP/IP, DNS, HTTP/HTTPS, and troubleshooting |
| **CI/CD and release engineering** | GitHub Actions, automated tests, container builds, security checks, and release workflows |
| **Containers and registries** | Docker, Docker Compose, and GitHub Container Registry (GHCR) |
| **Container orchestration** | Kubernetes, Kustomize, Helm, workload configuration, probes, and resource management |
| **GitOps and deployment management** | Argo CD, declarative configuration, automated-sync settings, and immutable image references |
| **Cloud-native security** | IAM and least privilege, non-root containers, image scanning, CycloneDX SBOMs, RBAC, and network policies |
| **Observability and reliability** | Prometheus, Grafana, metrics, alert rules, health checks, and reliability fundamentals |

**Scope note:** These areas represent a combination of current portfolio implementations, source-controlled configurations, and active learning. They do not imply production experience or deployment of every listed technology.

## Featured Engineering Projects

The projects below demonstrate how I am developing capability across **cloud infrastructure, platform configuration, software delivery, and operations**. They are grouped by engineering responsibility, and each status statement describes what is currently available—not what I intend to claim as completed.

### Cloud Infrastructure and Platform Engineering

#### 1. AWS Infrastructure Foundation with Terraform

[**View Terraform source**](https://github.com/MD-SH0HAN/PORTFOLIO/tree/main/projects/laboratory/infrastructure/terraform)

An Infrastructure as Code foundation covering:

- Multi-Availability Zone VPC layout.
- Public and private subnet configuration.
- Amazon ECR repository with scan-on-push and lifecycle policy.
- Explicitly opt-in NAT and EKS resources.

**Status:** Source-ready Terraform configuration. It has not been applied to an AWS account.

#### 2. Kubernetes Workload Baseline

[**View Kubernetes configurations**](https://github.com/MD-SH0HAN/PORTFOLIO/tree/main/projects/laboratory/deploy/kubernetes)

Kubernetes workload configuration with operational and security considerations:

- Kustomize base and environment overlays.
- Startup, readiness, and liveness probes where applicable.
- CPU and memory requests and limits.
- Non-root security context and read-only root filesystem.
- RBAC, Horizontal Pod Autoscaler, PodDisruptionBudget, and NetworkPolicy.

**Status:** Source-ready configuration. No live cluster deployment is claimed.

### DevOps, Delivery, and Observability Engineering

#### 3. Container Image CI Workflow

[**View GitHub Actions workflow**](https://github.com/MD-SH0HAN/PORTFOLIO/blob/main/.github/workflows/laboratory-image.yml)

A source-controlled pipeline designed to demonstrate a responsible container build and release process:

- API test execution.
- Container image build.
- Trivy vulnerability-scanning gate.
- CycloneDX Software Bill of Materials (SBOM) generation.
- GHCR publication step and image-digest output.

**Status:** Workflow source is included. Successful publication to a remote registry has not been verified, so I do not claim a completed release.

#### 4. Observability Reference Lab

[**View project source**](https://github.com/MD-SH0HAN/PORTFOLIO/tree/main/projects/laboratory)

A locally runnable reference application and monitoring environment containing:

- Python HTTP API and automated tests.
- Dockerfile and Docker Compose configuration.
- Prometheus metrics and alert rules.
- Provisioned Grafana dashboard.

**Status:** Local reference implementation. Docker Compose run instructions are included. It is not presented as a production service.

### Additional Cloud and DevOps Work

| Project | Engineering scope | Current status |
|---|---|---|
| [Helm Chart](https://github.com/MD-SH0HAN/PORTFOLIO/tree/main/projects/laboratory/deploy/helm/laboratory-api) | Parameterized workload chart, probes, security settings, autoscaling, disruption budget, NetworkPolicy, and values schema | Source-ready; chart lint/render is configured in CI; no cluster release claimed |
| [Argo CD GitOps Application](https://github.com/MD-SH0HAN/PORTFOLIO/tree/main/projects/laboratory/deploy/gitops) | Argo CD Application for the Helm chart, automated sync, prune, self-heal, and content-digest image-pinning support | Source-ready; no live Argo CD synchronization claimed |
| [Portfolio Website](https://md-sh0han.github.io/PORTFOLIO/) · [Source](https://github.com/MD-SH0HAN/PORTFOLIO) | Technical documentation, project case studies, architecture explanations, and portfolio presentation | Built static website |

### How the project components fit together

The diagram below is a **conceptual map of the components represented across the portfolio**. It is not a claim that every stage is currently integrated into one live, end-to-end environment.

```mermaid
flowchart TB
  subgraph DELIVERY[Application delivery workflow]
    SRC[Application source and tests] --> CI[GitHub Actions workflow]
    CI --> BUILD[Container image build]
    BUILD --> SCAN[Trivy image scan]
    SCAN --> SBOM[CycloneDX SBOM]
    SBOM --> REG[GHCR publication step]
  end

  subgraph CLOUD[Cloud infrastructure foundation]
    TF[Terraform configuration] --> VPC[AWS VPC and subnet layout]
    TF --> ECR[Amazon ECR configuration]
  end

  subgraph DEPLOY[Workload and GitOps configuration]
    KUS[Kustomize base and overlays]
    HELM[Helm chart]
    ARGO[Argo CD Application configuration]
    ARGO -. references chart .-> HELM
  end

  subgraph OBS[Local observability lab]
    API[Python API] --> PROM[Prometheus]
    PROM --> GRAF[Grafana]
  end
```

## Technology Toolkit

I group tools by how they currently appear in my work. A tool listed in a configuration repository is not automatically a claim of production proficiency.

### Used in current portfolio implementations

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

### Infrastructure and delivery configurations in my repositories

<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="Amazon Web Services" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Kustomize-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kustomize" />
  <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white" alt="Helm" />
  <img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD" />
  <img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white" alt="Trivy" />
  <img src="https://img.shields.io/badge/GHCR-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub Container Registry" />
</p>

### Foundations I'm actively developing

<p>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Networking-TCP%2FIP-00599C?style=flat-square" alt="Networking and TCP/IP" />
  <img src="https://img.shields.io/badge/IAM_&_Cloud_Security-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="IAM and cloud security" />
  <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible" />
  <img src="https://img.shields.io/badge/SRE_&_Reliability-44546A?style=flat-square" alt="SRE and reliability" />
</p>

## Engineering Principles

The practices I aim to demonstrate in my cloud and DevOps work are:

- **Design infrastructure deliberately:** understand networking, identity, availability, security boundaries, and cost before deploying resources.
- **Treat infrastructure as code:** keep infrastructure and deployment changes reviewable, version-controlled, and repeatable.
- **Automate the delivery lifecycle:** use CI workflows to test, build, scan, package, and prepare software releases consistently.
- **Secure the software supply chain:** apply least privilege, scan container images, generate SBOMs, and prefer traceable immutable artifacts.
- **Build secure workloads:** use non-root execution, read-only filesystems where appropriate, resource controls, RBAC, and explicit network policies.
- **Make systems observable:** use metrics, health checks, dashboards, and actionable alerts to understand runtime behavior.
- **Design for failure and recovery:** consider readiness, resource limits, disruption, safe cleanup, and recovery procedures.
- **Document evidence honestly:** distinguish what is implemented, tested, configured, deployed, and still in progress.

## Learning Roadmap

My learning priorities follow the foundations needed to design, deliver, and operate cloud-hosted applications:

1. **Cloud and infrastructure foundations:** AWS core services, IAM, VPC networking, Availability Zones, and cost-aware design.
2. **Linux and networking:** processes, permissions, services, filesystems, Bash, TCP/IP, DNS, HTTP/HTTPS, TLS, and troubleshooting.
3. **Infrastructure as Code:** Terraform state, modules, variable design, plan review, and safe infrastructure lifecycle management.
4. **CI/CD and release engineering:** Git workflows, pipeline design, automated testing, container builds, artifact versioning, and release controls.
5. **Containers and orchestration:** image fundamentals, container security, Kubernetes workloads, services, probes, resources, Helm, and Kustomize.
6. **GitOps and cloud-native security:** Argo CD, image scanning, SBOMs, artifact traceability, IAM, and deployment controls.
7. **Observability and reliability:** metrics, logs, traces, alert quality, SLIs/SLOs, incident response, and recovery exercises.

My goal is to build depth in the fundamentals and demonstrate progress through working, reproducible, and documented engineering projects—not simply add more tools to a badge collection.

## GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MD-SH0HAN/MD-SH0HAN/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/MD-SH0HAN/MD-SH0HAN/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/MD-SH0HAN/MD-SH0HAN/output/github-contribution-grid-snake.svg" alt="GitHub contribution activity" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/stats-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile/stats-light.svg" />
    <img src="./profile/stats-light.svg" alt="GitHub contribution statistics" height="180" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/top-langs-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile/top-langs-light.svg" />
    <img src="./profile/top-langs-light.svg" alt="Most-used programming languages" height="180" />
  </picture>
</p>

<p align="center"><em>Design reliable cloud foundations. Automate software delivery. Operate with confidence.</em></p>

## Connect

<p align="center">
  <a href="https://github.com/MD-SH0HAN"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile" /></a>
  &nbsp;
  <a href="https://md-sh0han.github.io/PORTFOLIO/"><img src="https://img.shields.io/badge/Portfolio-0A101F?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio website" /></a>
  &nbsp;
  <a href="mailto:mohammad.and.shohan@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>
  &nbsp;
  <a href="https://outlook.office.com/mail/deeplink/compose?to=mohammad.and.shohan%40outlook.com"><img src="https://img.shields.io/badge/Outlook-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Outlook" /></a>
</p>

<p align="center"><em>Open to entry-level Cloud &amp; DevOps opportunities, technical discussions, and engineering collaboration.</em></p>
