<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because Approved stack. The workload is straightforward CRUD plus role-based access and transactional stock adjustments; FastAPI keeps the server lean for a small-scale internal tool and pairs cleanly with the React SPA and the scanning flow.

## Consequences

A lean framework means auth, RBAC and session handling are assembled from focused libraries rather than a batteries-included admin, which is appropriate for this MVP scope.
<!-- sdlc:auto:end adr -->