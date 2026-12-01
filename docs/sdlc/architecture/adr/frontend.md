<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because Approved stack. One responsive SPA serves warehouse tablets, phones and manager desktops, with mature in-browser camera barcode libraries so no native app or handheld hardware is needed. Reads the API base URL from VITE_API_BASE_URL and sends the session token as a Bearer header.

## Consequences

A browser camera scanner is adequate for an internal tool but less fast and robust than dedicated scanner hardware, which is explicitly out of scope.
<!-- sdlc:auto:end adr -->