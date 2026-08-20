# DevOps

SDE 2 is not an SRE interview. You must deploy, observe, and roll back **one** real app.

## Core

- [ ] Docker: multi-stage builds, layers, healthchecks, compose
- [ ] CI/CD: lint/test/build, preview envs, gates, rollback
- [ ] K8s literacy: pods, deployments, services, probes, HPA, config/secrets
- [ ] Cloud (AWS **or** GCP): VPC, load balancer, object storage, managed DB, IAM, CDN
- [ ] Releases: blue-green, canary, feature flags, circuit breakers
- [ ] Ops: dashboards, alerting, on-call, incident timeline
- [ ] IaC: Terraform basics, env parity, secrets management
- [ ] Prod security: network, secrets, dependency scanning

## Ship path (same app)

- [ ] Runs locally with compose (API + DB + Redis)
- [ ] CI green on PR
- [ ] Deployed to one environment
- [ ] Healthcheck + one dashboard + one paging-worthy alert
- [ ] Runbook: `notes/runbook.md`

## Incident you can walk

Detect → mitigate → communicate → postmortem → follow-up.

- [ ] Written once in `notes/` from a real or realistic story
