# InferScale: One ML Inference Service on Three Clouds
**Author:** Khaja Shabbir Ahmed
**Supervisor:** Gregor von Laszewski
**Keywords:** ML Inference, Cloud Computing, DevOps, AI, FastAPI, DistilBERT, PostgreSQL, Docker, Multi‑Cloud, Prometheus, Grafana

## Project Overview
InferScale implements a three‑tier machine‑learning service that runs the same containers on three different clouds – a local Multipass VM, the Jetstream2 OpenStack cloud, and AWS EC2 – using the class `cmx vm` tool for provisioning.  Users submit text to a FastAPI backend that runs a **DistilBERT** sentiment‑analysis model; results are stored per‑user in a PostgreSQL database and displayed via a lightweight React‑style web page served by nginx.  The prototype showcases repeatable, automated deployment, cross‑cloud performance comparison, and AI‑assisted analysis in a cloud‑native stack.

## Cloud Computing
Each cloud hosts the same **Docker Compose** stack (web, api, db).  The `make deploy` script creates a VM with `cmx vm`, installs Docker, builds the images, and starts the services.  The repository includes cloud‑specific configuration (e.g., security‑group rules for Jetstream, floating‑IP handling for AWS) and a detailed architecture diagram in `project/images/architecture.svg`.  The solution demonstrates how to abstract away provider differences while still leveraging native features like floating IPs and instance sizing.

## DevOps
Automation is driven by a comprehensive **Makefile** that provides targets for deployment (`make deploy`), lifecycle control (`make start`, `make stop`, `make destroy`), testing (`make test`), and monitoring (`make monitor`).  CI is defined in `.github/workflows/ci.yml` and runs unit tests, security scans (gitleaks, Trivy), and Docker image builds on each push.  The project also supplies a `loadtest` script based on Locust to benchmark latency and throughput across the three clouds, and a `client.py` utility that implements fail‑over by routing requests to the next healthy cloud.

## AI
The AI component is the **DistilBERT** sentiment‑analysis model served by the FastAPI backend.  Requests to `/api/predict` return a label (POSITIVE/NEGATIVE) and a confidence score; an optional `min_score` threshold enables an **AI review filter** that returns `UNCERTAIN` for low‑confidence predictions.  The model is cached in the container and loaded once at service start, providing sub‑100 ms inference on modest VMs.  All AI outputs are validated with Pydantic schemas before being persisted, ensuring type safety and robustness.

## Cross‑Domain Integration
InferScale tightly couples the three domains:
* **Cloud:** `cmx vm` abstracts VM creation, networking, and teardown across Multipass, Jetstream, and AWS, enabling a single deployment script to operate on any provider.
* **DevOps:** The Makefile, GitHub Actions CI, and Docker health checks ensure reproducible builds and automated verification of each deployment step.
* **AI:** The FastAPI service integrates the DistilBERT model for inference, with budgeting and fallback logic that maintains service availability even when the AI component fails.
This integration illustrates a practical workflow for building, testing, and comparing AI‑enabled services across heterogeneous cloud environments.

## References
- Repository URL: [https://github.com/cloudmesh-ai-luc/shabbir04](https://github.com/cloudmesh-ai-luc/shabbir04)  
- Report URL: [https://github.com/cloudmesh-ai-luc/shabbir04/blob/main/project/project.md](https://github.com/cloudmesh-ai-luc/shabbir04/blob/main/project/project.md)  
- Documentation/Manual URL: [https://cloudmesh-ai-luc.github.io/shabbir04/](https://cloudmesh-ai-luc.github.io/shabbir04/)