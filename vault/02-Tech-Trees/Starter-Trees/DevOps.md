---
type: starter-tree
tree: DevOps
---

# Starter Tree — DevOps / Platform

Roots into Foundations: Command Line Basics, Version Control with Git, How the Internet Works.

- **Linux Fundamentals** (1, Command Line Basics | 10h) — filesystem, permissions, processes, services, package managers, ssh
- **Networking for Ops** (1, How the Internet Works | 8h) — TCP/UDP, ports, firewalls, DNS in practice, TLS/certs, reading a packet capture once
- **Shell Scripting & Automation** (2, Linux Fundamentals | 6h) — bash scripts, exit codes, cron; a taste of Python for bigger scripts
- **Containers** (2, Linux Fundamentals | 8h) — Docker: images, layers, volumes, networks, Compose; writing lean Dockerfiles
- **CI/CD Pipelines** (3, Containers + Version Control with Git | 8h) — GitHub Actions (or similar): build/test/deploy pipelines, secrets, artifacts
- **Cloud Fundamentals** (3, Networking for Ops + Linux Fundamentals | 10h) — one provider (AWS/GCP/Azure): compute, storage, IAM, VPC basics, the bill
- **Infrastructure as Code** (4, Cloud Fundamentals | 8h) — Terraform/OpenTofu: state, plan/apply, modules; why clicking in consoles doesn't scale
- **Monitoring & Observability** (4, CI/CD Pipelines + Cloud Fundamentals | 8h) — metrics/logs/traces, one stack (Grafana/Prometheus or vendor), alerts that don't cry wolf
- **Container Orchestration** (5, Containers + Infrastructure as Code | 12h) — Kubernetes: pods, deployments, services, ingress, when you genuinely don't need it
- **Incident Response Basics** (5, Monitoring & Observability | 5h) — on-call hygiene, runbooks, blameless postmortems
- **Capstone: Automated Platform** (6, Container Orchestration + Monitoring & Observability + CI/CD Pipelines | 15h) — an app deployed via IaC + CI/CD with monitoring and a runbook
