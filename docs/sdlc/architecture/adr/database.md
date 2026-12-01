<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Approved stack. Transactional safety with row-level locking keeps on-hand counts correct when two staff touch the same item, and a single database holds the catalog, locations, movement audit and powers the on-hand views for a few thousand SKUs. Catalog search runs directly in PostgreSQL — no separate search service added.

## Consequences

A single relational store is simple and consistent; horizontal scaling is unnecessary at a handful of concurrent users.
<!-- sdlc:auto:end adr -->