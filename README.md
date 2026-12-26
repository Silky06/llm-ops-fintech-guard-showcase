# LLM-Ops FinTech Guard

**Production-oriented AI engineering | Asynchronous inference | Kubernetes autoscaling | Observability | FinOps**

LLM-Ops FinTech Guard is a personal engineering project exploring how to design, test and operate an asynchronous financial text analysis platform with limited hardware resources and a zero cloud infrastructure budget.

The platform processes financial news, extracts entities and topics, and assesses market sentiment. Beyond model integration, the project focuses on the reliability, scalability, reproducibility and economics of the surrounding system.

This repository is a public technical showcase. The complete implementation and detailed engineering documentation are maintained separately.

## Key results

| Engineering area | Observed result |
|---|---|
| Asynchronous processing | **+136% job throughput** when scaling from one to three workers |
| End-to-end latency | **−79.6% P95 latency** in the same scaling experiment |
| HTTP API | **414.25 requests/s** on the health endpoint with 100 virtual users |
| Event-driven autoscaling | **300/300 jobs completed**, with Redis backlog and pending messages returning to zero |
| Continuous integration | **61 automated tests passed**; latest documented successful run on `main`: **44 seconds** |
| Cloud infrastructure | **EUR 0 in cloud infrastructure costs** during local validation |

Infrastructure performance and autoscaling were evaluated with a mock inference backend. Real LLM inference was tested separately on a local CPU. AWS EKS and GPU inference have not been deployed.

## System architecture

![LLM-Ops FinTech Guard system architecture](docs/architecture.png)

The system separates HTTP request handling from inference processing:

1. FastAPI accepts a financial article and returns a job identifier.
2. Redis Streams stores the job for asynchronous consumption by an inference worker.
3. Independently scalable Python workers process jobs through the selected inference backend.
4. Workers store structured results in Redis and acknowledge processed messages.
5. Clients retrieve results through the REST API, while Prometheus and Grafana expose operational metrics.

This separation allows API capacity and inference worker capacity to be managed independently. It also makes queue waiting time visible as a distinct component of end-to-end latency.

## Technology stack

| Layer | Technologies |
|---|---|
| Application and validation | Python, FastAPI, Pydantic |
| Messaging and result storage | Redis Streams, consumer groups, Redis |
| Inference | Mistral 7B Instruct, Ollama, mock backend, OpenAI-compatible adapter |
| Containerization | Docker, Docker Compose |
| Orchestration | Kubernetes (Kind), HPA, KEDA |
| Observability | Prometheus, Grafana, PromQL |
| Infrastructure as Code | Terraform, AWS VPC and EKS configuration |
| Testing and automation | pytest, Locust, GitHub Actions, Terraform Test, kubectl/Kustomize, Gitleaks |

## Performance engineering

### Asynchronous pipeline: one worker vs. three workers

Locust benchmarks were conducted locally using Docker Compose, with the same workload of 15 virtual users and a mock inference backend. The final HTML reports are the reference measurements for this comparison.

| Metric | 1 worker | 3 workers |
|---|---:|---:|
| Completed jobs | 298 | 688 |
| Job throughput | 4.86 jobs/s | 11.47 jobs/s |
| Mean end-to-end latency | 2,188.89 ms | 515.08 ms |
| P95 end-to-end latency | 2,600 ms | 530 ms |
| Observed failures | 0 | 0 |

**Interpretation:** Adding worker capacity increased throughput by approximately 136% (2.36×) and reduced P95 latency by 79.6%. The API was already responsive; the main improvement came from increasing the processing capacity of the asynchronous pipeline and reducing queue-related delays.

Benchmark evidence: [one worker](docs/benchmarks/locust-1-worker.png) · [three workers](docs/benchmarks/locust-3-workers.png).

### HTTP API load testing

| Virtual users | Requests/s | P95 latency | Observed failures |
|---:|---:|---:|---:|
| 10 | 47.23 | 9 ms | 0 |
| 25 | 117.21 | 15 ms | 0 |
| 50 | 213.48 | 81 ms | 0 |
| 100 | 414.25 | 97 ms | 0 |

The 100-user run processed 24,728 health-check requests with no recorded failures.

**Interpretation:** A fast health endpoint does not imply fast AI inference. HTTP latency, queue waiting time and end-to-end job latency must be measured independently. These short, closed-loop tests do not establish maximum sustainable capacity.

[View the 100-user Locust report](docs/benchmarks/locust-health.png).

### Real local LLM inference

To evaluate real model behavior separately from infrastructure performance, I ran Mistral 7B Instruct v0.3 (GGUF Q4_K_M) through Ollama on an Intel Core i5-1235U laptop with 15.68 GB RAM, using CPU inference.

| Metric | Observed result |
|---|---:|
| Completed synthetic analyses | 6/6 |
| Valid structured JSON outputs | 6/6 |
| Predictions matching exploratory sentiment expectations | 6/6 |
| Mean inference latency | 25.53 s |
| Mean end-to-end latency | 25.64 s |
| Mean generation throughput | 4.53 tokens/s |

The six-article exploratory evaluation included positive, negative and neutral sentiment, French and English text, negation, and a prompt-injection scenario. A separate local experiment also validated the OpenAI-compatible Ollama interface.

**Interpretation:** Quantization enabled real local inference without a dedicated GPU, but CPU latency remains a major constraint. Six synthetic examples cannot establish general model accuracy or security against prompt injection. No GPU performance conclusions can be drawn from these measurements.

## Kubernetes and autoscaling

The application was deployed to a local Kind cluster using mock inference to validate orchestration independently of GPU requirements.

- **HPA:** CPU-based API autoscaling from one to three replicas, with scale-down after load decreased.
- **KEDA:** Event-driven worker autoscaling from zero to four replicas, based on Redis consumer-group lag.
- **Reliability:** Kubernetes self-healing, readiness and liveness probes, resource requests and limits, persistent Redis storage, and graceful worker shutdown.

| KEDA burst benchmark | Observed result |
|---|---:|
| Submitted / completed synthetic articles | 300 / 300 |
| Failed or unresolved jobs | 0 |
| Observed duration | 31.51 s |
| Completed jobs per second | 9.52 |
| Maximum available worker replicas | 4 |
| Remaining Redis lag / pending messages | 0 / 0 |

**Interpretation:** Event-driven scaling matches worker capacity to queued work and permits scale-to-zero during idle periods. Pod-level scaling does not by itself guarantee cloud cost savings: underlying compute capacity must also be released.

## Observability

Prometheus collects metrics from the API and individual worker replicas, including HTTP latency, inference latency percentiles, Redis backlog, job throughput, active inference, CPU and memory usage, and service availability. DNS-based worker discovery was validated with three healthy worker targets.

Grafana provides performance and FinOps dashboards; alerting rules cover service unavailability, queue problems and inference failures.

![Historical Grafana monitoring during local load testing](docs/benchmarks/grafana-observability.png)

*Historical mock-backend dashboard capture, predating the worker discovery improvement. Token throughput is unavailable when no real tokens are generated; the Locust final reports above are the reference for the horizontal scaling comparison.*

## FinOps: balancing performance and cost

My MIAGE background, combining computer science and business management, helped me approach this project from both a technical and an economic perspective. With limited hardware and no cloud budget, I chose to validate the architecture locally before preparing cloud infrastructure.

The FinOps component estimates unit economics from measured inference durations, configurable compute rates and infrastructure utilization.

For example, using a **hypothetical EUR 0.50/hour compute rate** and the historical local CPU inference benchmark:

| Assumed utilization | Simulated cost per 1,000 articles |
|---:|---:|
| 100% | EUR 3.55 |
| 50% | EUR 7.09 |
| 25% | EUR 14.18 |

An additional illustrative scenario comparing six daily compute hours with always-on compute gives a theoretical 75% reduction in compute cost, assuming capacity is actually released during idle hours.

These are simulations, not AWS billing data or GPU inference cost predictions. The estimates exclude additional cloud service costs and are not guarantees of future savings.

## AWS EKS preparation — not deployed

Terraform modules define the target VPC and Amazon EKS infrastructure, including separate CPU and optional GPU node groups. Kubernetes manifests prepare the worker and vLLM inference workloads for a future GPU deployment.

Cost-control measures include explicit deployment authorization, EKS and NAT Gateway disabled by default, optional GPU Spot capacity with zero initial GPU nodes, capacity limits, and inference deployments initialized with zero replicas.

Infrastructure validation used mocked AWS providers and static Kubernetes checks. No AWS resources were provisioned and no GPU inference was executed. These guardrails reduce accidental provisioning risks; they do not impose a cloud billing limit.

## Continuous integration and validation

The GitHub Actions workflow runs three independent validation jobs:

| Validation category | Result |
|---|---|
| Python | 46 unit tests + 8 integration tests passed |
| Terraform | 7 mocked infrastructure tests passed |
| Kubernetes | Kustomize rendering and local YAML validation passed |
| Total automated tests | **61 passed** |

![Successful GitHub Actions run on the main branch](docs/benchmarks/github-actions-ci.png)

The recorded full workflow completed in 48 seconds; a subsequent successful run on `main` completed in 44 seconds. Cross-platform Terraform provider checksums, dependency locking, pinned GitHub Actions and read-only workflow permissions strengthened reproducibility.

A local Gitleaks scan of 17 commits detected no secrets under the scan's configured rules. This is not a comprehensive security audit. Continuous cloud deployment is deliberately disabled.

## Current limitations and future work

- Real AWS EKS deployment and GPU-accelerated vLLM benchmarking are pending.
- Mock load tests are short and local; long-duration capacity and distributed load testing remain to be established.
- The LLM evaluation dataset is exploratory, not a comprehensive accuracy or security evaluation.
- Abrupt worker failure recovery, abandoned Redis message reclamation and exactly-once processing are not guaranteed.
- Production authentication, security hardening and Kubernetes-integrated monitoring require further validation.
- Actual cloud billing, node autoscaling and OpenCost integration remain future work.

## Key takeaway

Production-oriented AI engineering requires thinking about the entire system, not just the model. This project taught me to distinguish service responsiveness from inference performance, measure the effect of queueing, validate infrastructure changes reproducibly, and assess trade-offs between reliability, resource consumption and cost.

## Author and access

**Carla PURSON** — Master's student in MIAGE (IT & Business Management), interested in Data Science, MLOps, Data Engineering and AI Engineering.

This is a non-production engineering case study. Full source code, detailed documentation and raw benchmark artifacts are available upon request for technical discussions and recruitment purposes.
