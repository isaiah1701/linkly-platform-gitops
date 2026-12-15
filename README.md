# Linkly platform GitOps

This public repository contains only Kubernetes manifests and non-secret Helm values consumed by Argo CD. The Backstage source remains in the private application repository. Runtime credentials are read from AWS Secrets Manager through External Secrets; none belong in this repository.

The initial launch is a single-cluster demo: PostgreSQL uses one encrypted EBS `gp3` volume, and SonarQube Community Build uses its own PostgreSQL database. Each application landing page is configured for its native GitHub sign-in flow: Backstage uses curated GitHub User entities, Argo CD uses Dex, Grafana uses GitHub OAuth, and SonarQube uses GitHub authentication. Guest sign-in is limited to local development. This setup still needs callback registration, live SSO verification, and tested database backups before it is treated as production HA.
