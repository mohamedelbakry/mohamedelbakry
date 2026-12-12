# Mohamed Mahmoud ElBakry

Software engineering graduate (Cairo University, 2025), working as a freelance
DevOps and cloud engineer for about a year. I build the parts around an
application: containers, pipelines, infrastructure as code, and the monitoring
that tells you whether any of it is actually working.

Based in Egypt. [LinkedIn](https://www.linkedin.com/in/mohamed-mahmoud-elbakry-07566a21b/)

## What I work with

AWS, Docker, Linux, Git, CI/CD, Terraform, Kubernetes. Python for the small
services these projects run.

## Projects

Five repositories built to run, not to look impressive. Each one has a pipeline
that proves it works.

| Project | What it does |
| --- | --- |
| [cloud-native-platform](https://github.com/mohamedelbakry/cloud-native-platform) | A Python service and Postgres as a Helm chart with Kustomize overlays for dev and prod, deployed to a kind cluster by CI with a smoke test, plus Prometheus alerts and a Grafana dashboard. |
| [argocd-gitops-demo](https://github.com/mohamedelbakry/argocd-gitops-demo) | GitOps with Argo CD as an app of apps: CI installs Argo CD on kind, commits a manifest change and proves Argo CD applies it on its own. |
| [supply-chain-security](https://github.com/mohamedelbakry/supply-chain-security) | Trivy scanning, a tested policy gate, Syft SBOMs, keyless cosign signing and verification, and a deliberately vulnerable image the gate must refuse. |
| [observability-stack](https://github.com/mohamedelbakry/observability-stack) | Prometheus, Grafana, Loki and Alertmanager around two services, with a test that makes the alerts fire and fails the build when they do not. |
| [aws-three-tier-terraform](https://github.com/mohamedelbakry/aws-three-tier-terraform) | A VPC, ALB, ECS Fargate service and RDS Postgres in four Terraform modules, checked with plan-only tests against a mocked provider. |

## Smaller ones

[devops-app-docker](https://github.com/mohamedelbakry/devops-app-docker) · [devops-pipeline-github-actions](https://github.com/mohamedelbakry/devops-pipeline-github-actions) · [devops-terraform-aws-basics](https://github.com/mohamedelbakry/devops-terraform-aws-basics)
