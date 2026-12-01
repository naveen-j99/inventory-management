# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:87` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- GET /items
- GET /items/lookup
- GET /items/{id}
- GET /items/{id}/adjustments
- GET /locations
- GET /locations/{id}/items
- GET /stock/overview
- GET /users
- POST /auth/logout
- POST /items
- POST /items/{id}/adjustments
- POST /locations
- POST /users
- POST /users/{id}/deactivate
- POST /users/{id}/set-password
- PUT /items/{id}
- PUT /locations/{id}
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `f804ace`
<!-- sdlc:auto:end source -->
