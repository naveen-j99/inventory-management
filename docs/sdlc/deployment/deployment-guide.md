# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web App (SPA origin) | Amazon S3 + CloudFront | Static React 19 build | CDN edge cache, static | dev |
| Inventory API (API origin) | AWS App Runner (or ECS Fargate) | FastAPI 0.115 on Python 3.12 (Uvicorn) | 1 small instance, scale to 2 on demand for a handful of users | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single small instance with automated backups | dev |
| Email | External SMTP server | SMTP over TLS | External managed service | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Web_App__SPA_origin_["Web App (SPA origin)<br/>Amazon S3 + CloudFront"]
  n_Inventory_API__API_origin_["Inventory API (API origin)<br/>AWS App Runner (or ECS Fargate)"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Email["Email<br/>External SMTP server"]
  n_Web_App__SPA_origin_ -->|"HTTPS (Authorization: Bearer)"| n_Inventory_API__API_origin_
  n_Inventory_API__API_origin_ -->|"PostgreSQL/TLS"| n_Database
  n_Inventory_API__API_origin_ -->|"SMTP/TLS"| n_Email
```
<!-- sdlc:auto:end topology -->
