<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Azure
- GCP

## Decision Outcome

Chosen option: AWS, because Approved stack. Hosts the static SPA (S3 + CloudFront), the API, the managed PostgreSQL database (RDS) and outbound email reliably in one region, scaling down to a small, inexpensive footprint for one warehouse.

## Consequences

Two-origin hosting (SPA and API separate) requires CORS configuration, which is standard and already accounted for in this design.
<!-- sdlc:auto:end adr -->