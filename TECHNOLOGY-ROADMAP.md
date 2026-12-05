# 450-Day AI Infrastructure Engineering — Technology, Roles & Projects Roadmap

**Start:** Monday, 30 November 2026  
**Day 450:** Tuesday, 22 February 2028  
**Daily study limit:** exactly 210 minutes (3 hours 30 minutes)

This is the detailed companion to my GitHub profile. It maps the full learning path, tools, security topics, realistic role targets and portfolio projects across all 15 phases.

> **Career note:** Role targets are progression milestones, not guaranteed job outcomes. Apply when the stated foundations and project evidence are ready. Job requirements vary by employer and location. Keep learning status honest: planned, learning, practising or completed.

## 1. Daily operating system — 210 minutes, never more

| Activity | Time | How to use it |
|---|---:|---|
| TuteDude | 60 min | Follow the purchased course mapped to the current phase |
| YouTube / free resource | 30 min | One focused lesson that fills a roadmap gap |
| Hands-on lab | 60 min | Install, configure, build, test and troubleshoot |
| GitHub documentation | 30 min | Notes, commands, screenshots, project evidence and commit |
| Interview preparation | 30 min | Concepts, model answers and practice |
| **Total** | **210 min** | **3 hours 30 minutes** |

Every seventh day is the weekly review day: assessment, review and the phase project session all fit inside the same 210-minute limit. Do not extend the study day to compensate for unfinished work; adjust pace and continue.

## 2. The 15 phases

| Phase / days | Learning focus and key tools | Role targets to explore | Main project / evidence |
|---|---|---|---|
| **1 · Days 1–30** | IT support, hardware, Windows, OS fundamentals, Linux introduction, users, permissions, processes, filesystems, troubleshooting, ticket handling and basic security | IT Support Technician, Desktop Support, Service Desk Analyst, Junior IT Support | **Secure workstation & Linux support lab:** system inventory, user accounts, permissions, process checks, troubleshooting runbook and ticket examples |
| **2 · Days 31–60** | Linux administration and internals; systemd, services, storage, filesystems, Bash, SSH, TLS, TCP/IP, DNS, DHCP, VLAN, routing, BGP basics, advanced troubleshooting and network security | IT Support (stronger scope), Linux Support Technician, NOC Technician, Junior Linux Administrator | **Linux server and network operations lab:** hardened SSH, systemd service, disk/storage checks, DNS/network troubleshooting, VLAN/BGP concepts and security checklist |
| **3 · Days 61–90** | Deep Python, Bash, Git, DSA, testing, debugging, clean code, APIs; light introductions to Go, C++ and Rust; concurrency and multithreading foundations | Junior Automation Engineer, Python Support / Operations, Technical Support Engineer, Junior Software Engineer (where coding evidence meets requirements) | **Infrastructure automation toolkit:** Python/Bash utilities, log analyser, health checks, tests, Git workflow and clear documentation |
| **4 · Days 91–120** | SQL, PostgreSQL, DBMS, FastAPI, REST APIs, authentication, OAuth, gRPC basics, Redis, Kafka, backend design, integrations and system design foundations | Junior Backend Developer, API Support Engineer, Cloud Support Associate, Application Support Engineer | **Secure service platform:** FastAPI + PostgreSQL + Redis, REST endpoints, OAuth/authentication flow, tests, API documentation and security review |
| **5 · Days 121–150** | AWS cloud engineering: IAM, EC2, VPC, S3, EBS, RDS, Route 53, ELB/load balancing, CloudWatch, backups, AWS CLI, networking, cost controls and Terraform basics | AWS Cloud Support Associate, Junior Cloud Engineer, Cloud Operations Engineer, Associate Cloud Administrator | **Secure AWS three-tier environment:** VPC, subnets, IAM least privilege, EC2, S3, RDS, load balancing, monitoring, backup plan and Terraform. **AWS foundation target: by Day 150 (about five months).** |
| **6 · Days 151–180** | Docker, Kubernetes, Terraform, Ansible, Azure and GCP foundations, cloud security, Kubernetes RBAC, Network Policies, storage, ingress, secrets and multi-cloud comparison | Junior DevOps Engineer, Cloud Engineer, Cloud Operations Engineer, Container Support Engineer | **Multi-cloud container deployment:** containerised service, Kubernetes manifests, RBAC, Network Policies, persistent storage, Terraform/Ansible automation and security notes |
| **7 · Days 181–210** | CI/CD, GitHub Actions, Jenkins, Helm, Argo CD, GitOps, Vault, OPA/policy as code, SAST, DAST, SCA, Trivy, SBOM, Syft, Cosign, signing and supply-chain security | Junior DevOps Engineer, Build/Release Engineer, CI/CD Engineer, Cloud Security Associate | **Secure GitOps delivery pipeline:** build/test/scan, SBOM generation, image signing and verification, policy checks, Helm deployment and Argo CD sync |
| **8 · Days 211–240** | Platform engineering, Backstage, internal developer platforms (IDPs), platform APIs, governance, Kubernetes Operators, NVIDIA GPU Operator, GPU scheduling, multi-tenancy and platform security | Platform Engineer (junior/associate where available), Kubernetes Operations Engineer, Developer Platform Engineer | **Self-service platform starter:** Backstage service catalogue/template, Kubernetes deployment workflow, policy guardrails and GPU Operator/scheduling lab or documented simulation if hardware is unavailable |
| **9 · Days 241–270** | ML foundations, NumPy, Pandas, PyTorch, neural networks, Transformers, Hugging Face, ONNX, data preparation, model training and evaluation | Junior ML Engineer (foundation roles), ML Platform Support, AI/ML Operations Associate | **Reproducible ML experiment:** data pipeline, train/evaluate a model, export to ONNX, track metrics and document limitations |
| **10 · Days 271–300** | MLOps, MLflow, DVC, experiment tracking, data/model versioning, ML pipelines, deployment, monitoring, reproducibility and security | MLOps Engineer (junior/associate), ML Platform Engineer (entry pathway), Model Operations Engineer | **MLOps lifecycle pipeline:** version data/model, track experiments, run a pipeline, deploy a model endpoint and monitor it |
| **11 · Days 301–330** | RAG, embeddings, vector databases, LangChain, LangGraph, MCP, agentic AI, tool calling, multi-agent workflows, evaluation, OpenAI, Azure OpenAI, AWS Bedrock, Vertex AI, n8n, enterprise integrations and secure AI application design | AI Application Engineer (junior), LLM Application Developer, AI Automation Engineer, Agentic AI Developer (project-based entry pathway) | **Secure enterprise RAG assistant:** retrieval, vector store, LangGraph/tool use, MCP integration, evaluation, access control, prompt-injection testing and cost notes |
| **12 · Days 331–360** | Inference engineering: vLLM, NVIDIA Triton Inference Server, SGLang, TensorRT-LLM, KServe, model serving, KV cache, continuous batching, quantisation, speculative decoding, latency/throughput benchmarking and Nsight Systems | AI Infrastructure Engineer (specialist pathway), Inference Platform Engineer, ML Serving Engineer, AI Platform Engineer | **Production-style LLM inference platform:** deploy a model server, expose API, benchmark latency/throughput, compare batching/quantisation options, add monitoring and security controls |
| **13 · Days 361–390** | CUDA programming, GPU architecture and memory hierarchy, CUDA kernels, CUTLASS, Nsight Compute, DCGM, MIG, NVLink, GPU memory management, profiling, optimisation and FP16/BF16/FP8/INT8/INT4 | GPU Infrastructure Engineer (specialist pathway), GPU Performance Engineer, AI Performance Engineer | **GPU performance investigation:** CUDA exercises, memory/profile analysis, DCGM metrics and a benchmark report. Use cloud/lab GPU access where available; document hardware limits honestly |
| **14 · Days 391–420** | Distributed AI/HPC: MPI, OpenMPI, Slurm, Apptainer, NCCL, Ceph, Lustre, NVMe storage, RDMA, RoCE, InfiniBand, tensor parallelism, pipeline parallelism, multi-GPU/multi-node concepts and cluster benchmarking | Distributed Systems Engineer (infrastructure pathway), HPC Systems Engineer (junior pathway), AI Cluster Operations Engineer | **Distributed AI/HPC cluster design:** Slurm job workflow, MPI/NCCL concepts, storage/network architecture, multi-node benchmark plan and fault/security analysis |
| **15 · Days 421–450** | SRE, OpenTelemetry, Prometheus, Grafana, logs/metrics/traces, SLIs, SLOs, error budgets, incident response, chaos engineering, HA, disaster recovery, capacity planning, FinOps and GPU cost optimisation | Site Reliability Engineer (junior pathway), Cloud Reliability Engineer, AI Infrastructure / Platform Operations Engineer, FinOps-aware Infrastructure Engineer | **Secure, observable AI platform capstone:** deploy inference workload, instrument telemetry, define SLOs, test failure recovery, document HA/DR, capacity and GPU cost optimisation |

### Career progression and application windows

| Milestone | Target roles to begin exploring/applying for | Evidence expected |
|---|---|---|
| Days 30–60 | IT Support, Desktop Support, Service Desk | OS/hardware troubleshooting, ticket examples, basic networking and support documentation |
| Days 60–90 | Linux Support, NOC / Technical Support | Linux administration, SSH, logs, permissions and network troubleshooting labs |
| Days 120–150 | AWS / Cloud Support, Junior Cloud Operations | AWS networking/IAM/compute/storage project, monitoring, backup and security evidence |
| Days 180–210 | Junior DevOps, Cloud Engineer | Docker/Kubernetes basics, IaC, CI/CD, automation and secure deployment project |
| Days 240–300 | Platform / MLOps pathway roles | Kubernetes/platform project, ML pipeline, deployment and monitoring evidence |
| Days 330–360 | AI application / AI platform / inference pathway roles | RAG or agentic AI project plus model-serving and benchmark evidence |
| Days 390–450 | GPU / distributed AI / SRE specialist pathway roles | GPU profiling, distributed systems, observability, reliability and capstone evidence |

**Important:** AWS is intentionally prioritised in Phase 5, with the goal of completing a strong AWS Cloud Engineer foundation by Day 150. Real job readiness also depends on practical depth, interview performance, communication, employer requirements and experience. Do not wait until Day 450 to apply for suitable earlier-stage roles.

## 3. TuteDude course mapping

Use purchased TuteDude courses as the 60-minute structured-learning block when their content matches the current phase. Use free resources for tools not covered by the purchased courses.

| TuteDude course | Roadmap mapping |
|---|---|
| Linux (32h 45m) | Phases 1–2; follow the supplied Linux module schedule below |
| Cybersecurity | Security foundations in Phases 1–2 and security practices throughout all phases |
| Ethical Hacking | Security testing concepts, only in authorised labs; supports security learning across phases |
| DSA with Python | Phase 3; revisit problem-solving and complexity as needed |
| Python | Phase 3 and automation, APIs, ML/AI work in later phases |
| C++ | Light introduction in Phase 3; deepen concurrency/parallel concepts when required in Phases 13–14 |
| SQL | Phase 4 and database work in later phases |
| DBMS | Phase 4; data and storage concepts later |
| System Design | Phases 4–5 foundations, then revisit for platform, distributed AI and capstone design |
| AWS Cloud Practitioner | Phase 5 AWS foundations |
| Cloud Computing | Phases 5–6, including cloud concepts and multi-cloud foundations |
| Terraform / IaC | Phase 5 introduction; deeper use in Phases 6–8 |
| Cloud Security | Phase 5–7 and revisited in every later project |
| Docker and Kubernetes | Phase 6; advanced Kubernetes and platform work in Phases 7–8 and 12–15 |
| DevOps | Phases 6–8, especially CI/CD, automation and GitOps |
| NLP | Phase 9 and Phase 11 foundations |
| GenAI | Phase 11 |
| LLM | Phases 11–12 |
| n8n | Phase 11 automation and integration workflows |

**Syllabus accuracy rule:** Do not invent TuteDude module names or lecture numbers. Use the exact module/lecture titles only after the course syllabus or course screen has been supplied and checked. If a course does not cover a roadmap tool, use a free alternative resource.

### TuteDude Linux module schedule supplied for this plan

| Module | Days | Topic as supplied |
|---|---:|---|
| 01 | Day 1 | Module 01 |
| 02 | Days 1–3 | Module 02 |
| 03 | Days 4–6 | Virtualization |
| 04 | Days 7–10 | System Access and File System |
| 05 | Days 11–19 | Linux Fundamentals |
| 06 | Days 20–27 | System Management |
| 07 | Days 28–31 | Shell Scripting |
| 08 | Days 32–46 | Linux Networking |
| 09 | Days 47–54 | Disk Partition |
| 10 | Days 55–57 | Projects |
| 11 | Day 58 | Resume |
| 12 | Days 59–60 | Exam and Interview Preparation |

The supplied schedule has overlapping Day 1 entries for Modules 01 and 02. Confirm the exact course interface before assigning a specific lecture to Day 1; do not guess the module names for the entries that have not been provided.

## 4. Cross-phase skills that must not be skipped

### Software engineering
- Python depth, Bash scripting, Git and GitHub
- Data structures and algorithms
- Testing, debugging, clean code and code review habits
- C++ foundations, concurrency and multithreading
- Light Go and Rust introductions before deeper specialisation

### Backend and enterprise engineering
- FastAPI, PostgreSQL, REST APIs, authentication and OAuth
- gRPC basics, Redis, Kafka and integrations
- Security, customer requirements, API documentation and technical communication

### System design and production engineering
- Scalability, caching, load balancing and architecture trade-offs
- Distributed systems, fault tolerance, replication and concurrency
- GPU optimisation, monitoring, reliability and capacity planning

### Agentic AI
- LangGraph, tool calling, multi-agent workflows and evaluation
- RAG, embeddings, vector databases, MCP and secure integrations
- OpenAI, Azure OpenAI, AWS Bedrock and Vertex AI foundations

### Frontend and communication
- HTML, CSS, JavaScript and React only to the level required by a project
- Client discovery, requirements clarification, presentations and clear technical explanations

### Security as an engineering requirement
Security is included in every phase, not postponed to a single security module. Every project must include a security section covering relevant identity/access, secrets, network exposure, dependencies, data protection, vulnerability checks and operational risks.

## 5. Milestones

| Day | Milestone |
|---:|---|
| **60** | Strong Linux administration and networking foundations; begin applying for relevant IT Support / Linux Support roles |
| **150** | AWS cloud engineering foundation and secure AWS portfolio project; begin applying for suitable Cloud Support / Junior Cloud roles |
| **240** | DevOps, GitOps and platform engineering foundations; publish a platform engineering project |
| **330** | ML/MLOps and secure agentic AI/RAG application foundations |
| **360** | Model inference serving and benchmarking project |
| **390** | CUDA/GPU programming and profiling evidence, with hardware limitations clearly documented |
| **420** | Distributed AI/HPC architecture and cluster workflow project |
| **450** | Integrated AI infrastructure capstone with SRE, observability, security, HA/DR and FinOps |

The later GPU and distributed systems phases should be extended if the concepts need more time. Depth and evidence matter more than rushing to meet a calendar date.

## 6. GitHub repository structure

The primary daily learning repository remains:

`450-days-ai-infrastructure-engineer`

Suggested structure:

```text
450-days-ai-infrastructure-engineer/
├── README.md
├── 01-it-support/
│   ├── day-001/
│   │   ├── README.md
│   │   ├── notes.md
│   │   ├── commands.md
│   │   ├── lab-steps.md
│   │   ├── screenshots/
│   │   └── troubleshooting.md
│   └── ...
├── 02-linux-networking/
├── 03-programming-automation/
├── 04-backend-databases/
├── 05-aws-cloud/
├── 06-containers-kubernetes/
├── 07-devops-gitops-security/
├── 08-platform-engineering/
├── 09-machine-learning/
├── 10-mlops/
├── 11-agentic-ai-llm/
├── 12-ai-inference/
├── 13-gpu-performance/
├── 14-distributed-ai-hpc/
├── 15-sre-finops-capstone/
├── security/
├── system-design/
├── interview-preparation/
├── weekly-assessments/
└── projects/
```

Every day gets a folder such as `01-it-support/day-001/` with the daily learning record, notes, commands, lab steps, screenshots and troubleshooting. Keep credentials, API keys, passwords, private keys, personal data and `.env` files out of GitHub. Use placeholders and secret-management tools instead.

## 7. Project quality standard

Every major project should contain:

1. Problem statement and requirements
2. Architecture diagram and design choices
3. Prerequisites and setup instructions
4. Implementation and reproducible commands
5. Security design and threat considerations
6. Tests, validation and sample results
7. Monitoring, reliability and cost considerations where applicable
8. Troubleshooting and lessons learned
9. Future improvements

The AI Infrastructure portfolio is for selected engineering projects and case studies. The separate IT Support / Networking / Cloud portfolio remains for foundational coursework and practice questions.

## 8. Interview preparation

Interview preparation is included for 30 minutes every day and should grow with each phase:

- Fundamentals and troubleshooting for IT Support / Linux / Cloud Support
- Linux, networking, Python, SQL and AWS scenarios
- DevOps, CI/CD, Kubernetes, Terraform and security design
- Platform engineering, system design, ML/MLOps and enterprise integration
- AI inference, GPU performance, distributed systems, SRE and FinOps

Practise explaining not only *what* a tool does, but why it is used, how it fails, how to secure it, how to monitor it and what trade-offs it introduces.

## 9. Operating rules

- Keep the daily plan at exactly 210 minutes; never turn it into a four-hour schedule.
- Teach one roadmap day at a time when I request `DAY n`.
- Use the exact TuteDude course/module/lecture only when verified from the supplied syllabus.
- For free learning, provide one specific video/resource and a direct link when verified; otherwise provide a clear search phrase.
- Make labs beginner-friendly: what to install, where to practise, commands, expected results and cleanup.
- Include 10 interview questions from beginner to advanced, with a model approach for one answer.
- Include a security note, checklist and prerequisites for the next day.
- When I request `WEEK n`, test the previous six days, assign a small project task and grade my answers.
- When I type `SLOW`, reduce pace without dropping roadmap topics.
- End each daily lesson with the number of days completed.
- Fix and verify the Day 1 permissions command: `chmod 600 linux-notes/introduction.txt`, or first `cd linux-notes` and then run `chmod 600 introduction.txt`.
- Never ask me to upload passwords, API keys, private keys, `.env` files or personal data.

**Career ambition:** Build the technical depth and project evidence to compete for roles at leading technology and financial-services companies, including NVIDIA, Microsoft, Amazon, Google, Oracle, JPMorgan Chase, IBM and Meta. This roadmap is a structured development plan; hiring outcomes depend on demonstrated ability, experience and role requirements.
