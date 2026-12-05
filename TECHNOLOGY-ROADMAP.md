# Technology & Tools Roadmap

This document maps the tools, technologies and engineering concepts to my 450-day AI Infrastructure Engineering learning path.

> **Status policy:** This is a forward-looking learning plan. A tool is not considered a completed skill simply because it appears here. I will mark topics as learning, practising or completed only when supported by study notes, labs or project evidence.

## Learning status key

- **Planned** — scheduled for a later roadmap stage.
- **Learning** — currently studying the fundamentals.
- **Practising** — using the technology in a lab or exercise.
- **Completed** — core learning objectives and practical evidence have been documented.

## Stage-by-stage technology map

| Days | Stage | Tools and technologies | Core outcomes |
|---|---|---|---|
| 1–30 | IT support, hardware & operating systems | Windows, Linux overview, computer hardware, peripherals, BIOS/UEFI, PowerShell basics, system utilities | Diagnose workstation, OS, hardware and basic support issues |
| 31–60 | Advanced Linux & networking | Linux, Ubuntu, Bash, SSH, systemd, users/groups, permissions, processes, logs, TCP/IP, DNS, DHCP, subnetting, routing, switching, Wireshark concepts | Administer Linux systems and troubleshoot network connectivity |
| 61–90 | Programming & automation | Python, C++, Git, GitHub, VS Code, shell scripting, data structures and algorithms | Write scripts, solve programming problems and manage code with Git |
| 91–120 | Backend & databases | SQL, MySQL, PostgreSQL, Redis fundamentals, REST APIs, FastAPI, DBMS and system design foundations | Build and understand data-backed services and APIs |
| 121–150 | AWS cloud engineering | AWS IAM, EC2, S3, VPC, security groups, load balancing, autoscaling, CloudWatch, AWS CLI | Deploy and secure foundational cloud infrastructure |
| 151–180 | Cloud, containers & Kubernetes | Docker, container registries, Kubernetes, kubectl, YAML, Pods, Deployments, Services, ConfigMaps, Secrets, storage and ingress | Containerise applications and operate foundational Kubernetes workloads |
| 181–210 | DevOps, GitOps & supply-chain security | GitHub Actions, Jenkins, Terraform, Ansible, Helm, Argo CD concepts, CI/CD, artifact management, SBOM, image scanning and signing concepts | Automate build, test, deployment and infrastructure workflows |
| 211–240 | Platform engineering | Kubernetes platform patterns, Terraform, Helm, GitOps, service templates, developer portals/IDP concepts, policy as code, secrets management | Understand self-service infrastructure and standardised developer workflows |
| 241–270 | Machine learning & deep learning | Python, NumPy, pandas, scikit-learn, PyTorch, TensorFlow, Jupyter | Understand data preparation, model training, evaluation and inference basics |
| 271–300 | MLOps | MLflow, model registries, experiment tracking, pipeline concepts, workflow orchestration, model serving, monitoring and CI/CD for ML | Build repeatable model lifecycle and deployment workflows |
| 301–330 | AI infrastructure foundations | Linux, Docker, Kubernetes, Python, GPU architecture concepts, NVIDIA ecosystem, GPU drivers and monitoring concepts | Understand the compute, memory, networking and scheduling needs of AI workloads |
| 331–360 | AI inference engineering | vLLM, NVIDIA Triton Inference Server, TensorRT-LLM, KServe concepts, model serving APIs, batching, caching, quantisation and benchmarking | Deploy and evaluate model inference services |
| 361–390 | GPU performance engineering | CUDA fundamentals, NVIDIA profiling tools, Nsight Systems/Compute concepts, GPU utilisation and memory analysis, performance metrics | Investigate bottlenecks and reason about GPU performance |
| 391–420 | Distributed AI systems | Ray, Kubernetes, distributed computing concepts, high-speed networking concepts, storage and workload orchestration | Understand multi-node AI workloads and distributed execution |
| 421–450 | Advanced AI systems & capstone | Integrated cloud-native AI platform, inference serving, observability, security, automation, reliability and performance testing | Design, build, document and evaluate an end-to-end AI infrastructure project |

## Cross-cutting engineering practices

### Security
- Identity and access management; least privilege
- SSH, TLS and secure configuration
- Secrets handling and access boundaries
- Container and dependency vulnerability scanning
- Software supply-chain integrity and artifact provenance
- Network segmentation, logging and auditability

### Observability & reliability
- Metrics, logs and traces
- Prometheus and Grafana
- Health checks, alerting and service-level objectives
- Capacity planning, incident response and root-cause analysis
- Load, stress and failure testing

### Infrastructure & automation
- Infrastructure as Code with Terraform
- Configuration management with Ansible
- CI/CD pipelines
- GitOps workflows
- Repeatable environments and documented rollback procedures

## AI inference and GPU topics to explore in depth

| Topic | Tools / concepts |
|---|---|
| GPU compute | NVIDIA GPU architecture, CUDA fundamentals, GPU drivers |
| Model serving | vLLM, NVIDIA Triton Inference Server, TensorRT-LLM, KServe |
| Distributed execution | Ray, Kubernetes, distributed systems fundamentals |
| Performance | Throughput, latency, tokens per second, batching, concurrency |
| Optimisation | Quantisation, memory use, caching, scheduling and profiling |
| Operations | Metrics, logs, traces, health checks, autoscaling and reliability |

The specialist tools listed here are intended for the later roadmap phases. They will be introduced when the prerequisite Linux, programming, cloud, container and Kubernetes foundations are in place.

## How progress will be recorded

For each technology, I will add evidence such as:

- Notes explaining the concepts in my own words
- Commands, configuration and code from practical labs
- Screenshots or test output where useful
- A troubleshooting record
- A small project or integration when appropriate
- A clear statement of what I can and cannot yet do

## Important

This plan is a learning map, not a claim of professional experience, certification or mastery. The profile README and portfolio will be updated as practical work is completed. The 450-day study schedule remains capped at 210 minutes per day.
