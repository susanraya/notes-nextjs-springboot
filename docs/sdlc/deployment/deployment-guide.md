# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Static Site (S3 + CloudFront) | Next.js 15 static export | AWS S3 static hosting fronted by CloudFront CDN | CDN-served static assets, effectively unlimited for a single-user tool | dev |
| Backend Service (provisioned) | Spring Boot 4.1 | AWS (ECS Fargate or Elastic Beanstalk), single small instance | Single instance; carries no note traffic in this scope | dev |
| PostgreSQL Database (provisioned) | PostgreSQL 16 | AWS RDS for PostgreSQL 16, smallest instance | Single instance; no product data stored in this scope | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Static_Site__S3___CloudFront_["Static Site (S3 + CloudFront)<br/>Next.js 15 static export"]
  n_Backend_Service__provisioned_["Backend Service (provisioned)<br/>Spring Boot 4.1"]
  n_PostgreSQL_Database__provisioned_["PostgreSQL Database (provisioned)<br/>PostgreSQL 16"]
  n_Static_Site__S3___CloudFront_ -->|"HTTPS"| n_Backend_Service__provisioned_
  n_Backend_Service__provisioned_ -->|"JDBC/TLS"| n_PostgreSQL_Database__provisioned_
```
<!-- sdlc:auto:end topology -->
