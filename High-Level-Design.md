# High Level Design — StudySpot

This page documents the team's High Level Design for Sprint 2, building on the High Level Analysis produced in Sprint 1 (Context Diagram, Epics, Personas).

---

## 1. Why We Use (and Don't Use) UML

Our team chose to use **Sequence Diagrams** and a **Deployment Diagram** as our primary UML artifacts for this sprint.

- **Sequence Diagram**: Our system spans multiple independently deployed components (SvelteKit frontend, FastAPI backend, Turso database, Meilisearch search index, and a separate data ingestion pipeline). A sequence diagram makes the order of cross-component calls explicit, which reduces ambiguity between frontend and backend developers about who calls what and when.
- **Deployment Diagram**: Because the team runs a different topology locally (Docker Compose, embedded Turso file, local Meilisearch) than in production (Vercel + Turso Cloud), a deployment diagram prevents confusion about where each service actually runs and avoids environment-specific bugs being misdiagnosed as logic bugs.

We chose **not** to use a Class Diagram at this stage. The codebase is still an early scaffold with minimal domain logic (the core data contract is a single flat `Spot` object), so a full class diagram would add documentation overhead without adding clarity. We will revisit this once the domain model grows (e.g., once Favorites/Reviews entities are introduced).

We chose **not** to use a State Diagram this sprint, since none of the epics selected for this sprint involve complex multi-state entities yet.

---

## 2. Sequence Diagram — NYC Data Ingestion Flow

This diagram covers the flow our team is actively developing this sprint: pulling NYC Open Data records, normalizing them, and loading them into the serving database and search index.

```mermaid
sequenceDiagram
    participant Source as NYC Open Data
    participant Ingest as data/ingest.py
    participant File as spots.json
    participant DB as Turso DB
    participant Search as Meilisearch Index

    Source->>Ingest: Fetch raw place records (cafes, libraries)
    Ingest->>Ingest: Normalize fields (id, name, category, address, neighborhood, borough, lat/lng)
    Ingest->>Ingest: Validate against shared data contract
    Ingest->>File: Write normalized spots.json snapshot
    File->>DB: Load snapshot into Turso
    DB->>Search: Build/update search index from Turso records
    Search-->>DB: Index build complete
```

**Notes:**
- `ingest.py` is the only component allowed to write `spots.json` — this keeps the dataset reproducible and testable (`test_ingest.py` validates the mapping).
- The backend (FastAPI) never writes to `spots.json` directly; it only reads from Turso once data has been loaded.
- The search index is treated as derived data and can always be rebuilt from Turso.

---

## 3. Deployment Diagram

This diagram shows where each component actually runs, both locally and in production.

```mermaid
flowchart TB
    subgraph Browser["User's Browser"]
        UI[Web UI]
    end

    subgraph Prod["Production — Vercel"]
        FE_P[SvelteKit Frontend]
        BE_P[FastAPI Backend]
    end

    subgraph Cloud["Turso Cloud"]
        DB_P[(Turso Database - Production)]
    end

    subgraph Local["Local Development — Docker Compose"]
        FE_L[SvelteKit Dev Server]
        BE_L[FastAPI Dev Server]
        DB_L[(Embedded Turso File)]
        MS_L[Meilisearch]
    end

    UI --> FE_P
    FE_P -->|proxied /api/*| BE_P
    BE_P -->|network, env-scoped credentials| DB_P

    FE_L -->|proxied /api/*| BE_L
    BE_L -->|local file: URL| DB_L
    BE_L --> MS_L
```

**Notes:**
- In production, FastAPI connects to **Turso Cloud** over the network using environment-scoped credentials.
- Locally, the backend uses a **local file-based** Turso database (named volume), so no separate DB process is required.
- Preview deployments (feature PRs) use the **staging** Turso database; `main` uses the **production** database — these are kept separate to avoid test data leaking into production.

---

## 4. Sprint Progress Summary

This sprint, the team worked on the NYC library data ingestion feature (`feat/nyc-library-ingest`), including fixing CI failures and resolving a Vercel deployment configuration conflict (multiple frameworks detected in project root — resolved by explicitly specifying the `framework` field per service in `vercel.json`).