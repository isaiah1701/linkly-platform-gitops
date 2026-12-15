# Linkly platform GitOps

This public repository contains only Kubernetes manifests and non-secret Helm values consumed by Argo CD. The Backstage source remains in the private application repository. Runtime credentials are read from AWS Secrets Manager through External Secrets; none belong in this repository.

The initial launch is a single-cluster demo: PostgreSQL uses one encrypted EBS `gp3` volume, and SonarQube Community Build uses its own PostgreSQL database. Backstage and Argo CD show native GitHub sign-in buttons. Grafana and SonarQube use the shared, allowlisted GitHub OAuth session, with its sign-in page routed under each app hostname so login stays on that subdomain. Guest sign-in is limited to local development. This setup still needs live SSO verification and tested database backups before it is treated as production HA.
