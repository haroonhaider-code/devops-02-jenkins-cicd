# 02 — Jenkins CI/CD Pipeline

[← All 17 DevOps projects](https://github.com/haroonhaider-code/devops-projects)

A declarative Jenkins pipeline that checks out code, builds and tests it,
builds a Docker image, pushes it to a registry, and deploys it.

## Files

- `Jenkinsfile` — the full declarative pipeline.

## Pipeline stages

1. **Checkout** — pull the source from Git.
2. **Build** — install dependencies / compile (placeholder command).
3. **Test** — run the test suite; the pipeline stops if tests fail.
4. **Docker Build** — build the image tagged with the build number.
5. **Docker Push** — push to the registry using Jenkins credentials.
6. **Deploy** — roll out the new image (placeholder SSH/kubectl step).

## Before you run it

Replace the placeholders in the `Jenkinsfile`:

- `IMAGE_NAME` — your Docker Hub / registry image name.
- `docker-registry-creds` — a Jenkins username/password credential ID.
- Build/test commands for your stack (npm, mvn, pytest, ...).
- The deploy step for your target (SSH host, Kubernetes cluster, ...).

## Prerequisites

- Jenkins with the Docker Pipeline plugin
- Docker on the Jenkins agent
- A container registry account and a Jenkins credential for it

## What I learned

- Tag images with the build number, never only `latest`, so rollbacks are
  one command.
- Keep secrets in Jenkins credentials, never in the Jenkinsfile.
- A fast failing test stage saves more time than any other stage.

## About this project

This is a hands-on learning build by **Haroon Haider** (Network &
Infrastructure Engineer @ FAST NUCES), created by following the
[techntricks/mdevops-projects](https://github.com/techntricks/mdevops-projects)
project series, with my own starter code, notes, and configuration written
from scratch. It is one of 17 projects in the
[DevOps Projects index](https://github.com/haroonhaider-code/devops-projects).

Replace every placeholder (account IDs, image names, domains, key pairs,
hostnames) with your own lab values before running anything. No real
credentials are stored in this repository.

[Portfolio](https://haroonhaider.cv/) ·
[LinkedIn](https://www.linkedin.com/in/haroonhaider-it) ·
[GitHub](https://github.com/haroonhaider-code)
