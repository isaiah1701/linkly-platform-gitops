# Linkly platform GitOps

This public repository contains only Kubernetes manifests and non-secret Helm values consumed by Argo CD. The Backstage source remains in the private application repository. Runtime credentials are read from AWS Secrets Manager through External Secrets; none belong in this repository.

The initial launch is a single-cluster demo: PostgreSQL uses one encrypted EBS `gp3` volume, Backstage traffic is proxied through an allowlisted GitHub OAuth2 Proxy, and SonarQube is Community Build with its own PostgreSQL database. Backstage uses curated GitHub User entities for per-user identity; guest sign-in is limited to local development. This setup still needs an independent review, live SSO verification, and tested database backups before it is treated as production HA.
