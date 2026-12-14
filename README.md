# Linkly platform GitOps

This public repository contains only Kubernetes manifests and non-secret Helm values consumed by Argo CD. The Backstage source remains in the private application repository. Runtime credentials are read from AWS Secrets Manager through External Secrets; none belong in this repository.

The initial launch is a single-cluster demo: PostgreSQL uses one encrypted EBS `gp3` volume, Backstage guest mode and SonarQube are protected by Traefik BasicAuth, and SonarQube is Community Build with its own PostgreSQL database. Replace guest mode with team OIDC and add tested database backups before treating this as production HA.
