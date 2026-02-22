---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
inputDocuments: 
  - _bmad-output/planning-artifacts/research/market-capacity-intelligence-research-2026-02-22.md
  - _bmad-output/planning-artifacts/spike-prd.md
workflowType: 'architecture'
project_name: 'calenadr-sync'
user_name: 'Jaimoto'
date: '2026-02-22'
lastStep: 8
status: 'complete'
completedAt: '2026-02-22'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements (Hardened iCal Spike):**
- **Safe iCal Fetching**: Fetch and parse GCal `.ics` feed with strict validation (header checks).
- **Hardened Stateless Reconciliation**:
    - **UID-to-ExternalID Anchor**: Deep mapping between iCal `UID` and Asana `external_id`.
    - **Reconciliation Safety Gates**: Implement a "Threshold Check" to prevent bulk deletions during partial feed fetches or network errors.
    - **Persistence of Choice**: Respect manual Asana deletions by checking a 'Sync-Status' custom field (to avoid "Ghost Task" re-creation).
- **Sync Journaling**: Continuous logging to `journal.csv` with error state capture.

**Non-Functional Requirements:**
- **Parsing Security**: Fall-safe parsing (Stop-on-Error) to prevent data corruption.
- **Stateless Reliability**: Solving the "nuclear option" risk of stateless diffing through delta-change thresholds.
- **Performance**: Efficient O(N) array comparisons for small-scale datasets (<100 events).

**Scale & Complexity:**
- Primary domain: Resilient Integration Middleware.
- Complexity level: Medium-Low (Increased by safety gate logic).
- Estimated components: 4 (Safe Fetcher, Parser Guard, Diff Engine, Asana Adapter).

### Technical Constraints & Dependencies
- Input: GCal iCal URL.
- Auth: Asana PAT.
- Threshold: Deletion safety trigger set to 50% (configurable).

### Cross-Cutting Concerns Identified
- **Data Destructiveness**: mitigating the risks of automated CRUD operations.
- **Error Propagation**: ensuring a GCal error doesn't become an Asana catastrophe.

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
- **Reconciliation Engine**: Smart Diff using UID-to-ExternalID mapping.
- **API Client**: Raw Axios (v1.13.5) for direct Asana manipulation.
- **Identity**: Asana PAT stored in `.env`.
- **Wedge Source**: Secret iCal URL (no OAuth).

**Important Decisions (Shape Architecture):**
- **Statelessness**: Asana `external_id` is the primary source of truth for sync state.
- **Safety Gates**: Stop sync if deletion threshold exceeds 50%.

**Deferred Decisions (Post-MVP):**
- **Database**: SQL/NoSQL storage deferred until multi-user scaling.
- **Webhooks**: Event-driven sync deferred until GCal API/OAuth implementation.

### Data Architecture
- **Schema**: iCal `UID` (Mapped to Asana `external_id`).
- **Journal**: Local `journal.csv` capturing `timestamp`, `uid`, `action`, and `result`.

### Authentication & Security
- **Asana**: Personal Access Token (PAT) passed via Bearer header.
- **GCal**: Shared secret URL (read-only access).

### API & Communication Patterns
- **Protocol**: REST over HTTPS via Axios.
- **Error Handling**: `try-catch` wrapper on parser and API calls; halt sync on parse failure.

### Infrastructure & Deployment
- **Runtime**: Node.js (Long-running script or trigger via cron).
- **Environment**: Local dev via `ts-node`.

### Decision Impact Analysis

**Implementation Sequence:**
1. Initialize Project (Minimal TS).
2. Implement ICS Fetcher & Parser (`node-ical`).
3. Implement Asana Adapter (Axios + CRUD).
4. Implement Reconciliation Engine (The "Diff").
5. Add Safety Gates & Journaling.

## Implementation Patterns & Consistency Rules

### Naming Patterns
- **Files**: `kebab-case.ts` (e.g., `asana-adapter.ts`).
- **Variables/Functions**: `camelCase`.
- **Classes/Interfaces**: `PascalCase`.
- **Environment Variables**: `UPPER_SNAKE_CASE` (e.g., `ASANA_PAT`).

### Structure Patterns
- **Test Location**: Co-located with source files (e.g., `src/sync-engine.test.ts`).
- **Error Handling**: Adapters throw raw errors; Sync Root catches and handles logging to `journal.csv`.
- **Mapping**: Source data (iCal/Asana) is mapped to internal `camelCase` interfaces immediately upon ingestion.

### Process Patterns
- **Drift Protection**: Check `sync-status` custom field in Asana before performing updates to respect manual user overrides.
- **Fail-Fast Parsing**: Halt all operations if iCal parsing fails to prevent data corruption.
- **Journaling**: Every CRUD operation MUST be logged to `journal.csv` including the unique `UID`.

## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility:**
- Using raw Axios with a minimal TypeScript baseline is perfectly aligned for a "ruthless simplicity" spike. No framework overhead to fight.
- The `node-ical` choice provides robust async parsing which fits our polling-based script.

**Pattern Consistency:**
- The `kebab-case` file naming and `throw-on-error` pattern match the procedural nature of the sync loop.
- The mapping strategy ensures internal logic remains clean regardless of messy external API formats.

**Structure Alignment:**
- The directory layout strictly separates the iCal and Asana boundaries, critical for modular testing of the "Smart Diff" engine.

### Requirements Coverage Validation ✅

**Feature Coverage:**
- **iCal Fetching**: Fully supported by the `ical/` module.
- **CRUD Sync**: Covered by the `sync/diff-engine.ts` logic using Asana's `external_id`.
- **Safety Gates**: Explicitly addressed in `sync/safety-gates.ts` to prevent data loss.
- **Statelessness**: Verified; all state resides in source or Asana.

**Non-Functional Requirements Coverage:**
- **Observability**: Handled by the local `journal.csv` and root error logger.
- **Reliability**: Threshold-based gates protect against partial feed fetches.

### Implementation Readiness Validation ✅

**Decision Completeness:**
- All critical decisions (Axios v1.13.5, .env, UID anchor) are documented.

**Structure Completeness:**
- Every file and boundary revealed in Step 6 is mapped and accounted for.

### Architecture Completeness Checklist

- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed
- [x] Technical constraints identified
- [x] Cross-cutting concerns mapped
- [x] Critical decisions documented with versions
- [x] Technology stack fully specified
- [x] Integration patterns defined
- [x] Naming conventions established
- [x] Complete directory structure defined

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** HIGH

**Key Strengths:**
- Extremely lightweight and fast to pivot.
- Zero infrastructure costs (stateless).
- Robust safety mechanisms built into the core loop.

### Implementation Handoff

**AI Agent Guidelines:**
- Follow all architectural decisions exactly as documented.
- Use implementation patterns consistently across all components.
- Refer to this document for all architectural questions.

**First Implementation Priority:**
Initialize project: `npm init -y && npm install axios node-ical dotenv && tsc --init`

### Enforcement Guidelines
**All AI Agents MUST:**
- Use TypeScript for all logic.
- Log failures to the root-level error handler.
- Map external API keys to `.env` variables.

## Project Structure & Boundaries

### Complete Project Directory Structure

```
calenadr-sync/
├── README.md
├── package.json
├── tsconfig.json
├── .env                  # ASANA_PAT, GCAL_ICS_URL, ASANA_PROJECT_GID
├── .gitignore
├── journal.csv           # Sync Operations Log
├── src/
│   ├── main.ts           # Orchestrator / Entry point
│   ├── ical/
│   │   ├── ical-fetcher.ts
│   │   └── ical-fetcher.test.ts
│   ├── asana/
│   │   ├── asana-adapter.ts
│   │   └── asana-adapter.test.ts
│   ├── sync/
│   │   ├── diff-engine.ts
│   │   ├── diff-engine.test.ts
│   │   └── safety-gates.ts
│   ├── utils/
│   │   ├── logger.ts     # Handles journal.csv appends
│   │   └── mapper.ts     # Internal camelCase mapping
│   └── types/
│       └── index.ts      # Shared TS interfaces
└── dist/                 # Compiled JS output
```

### Architectural Boundaries

**API Boundaries:**
- **Asana API**: Outbound communication via Axios. Bound to `src/asana/`.
- **iCal Fetcher**: Inbound read-only stream from `.ics` URL. Bound to `src/ical/`.

**Component Boundaries:**
- **Reconciliation Engine**: The only part of the system that "sees" both iCal and Asana data. Responsible for the Diff logic.
- **Safety Gates**: Middleware-style check that executes before any destructive (Delete) operations are sent to the Asana Boundary.

**Data Boundaries:**
- **Internal Representation**: All external data is converted to internal types in `src/types/` before processing.
- **Stateless Anchor**: The `UID` properties never persist locally; they live only in the source feed and the Asana `external_id`.

### Requirements to Structure Mapping

- **iCal/ICS Fetching**: `src/ical/`
- **Asana Sync (CRUD)**: `src/asana/`
- **Stateless Mapping (UID)**: `src/sync/diff-engine.ts`
- **Safety Gates**: `src/sync/safety-gates.ts`
- **Journaling**: `src/utils/logger.ts` -> `journal.csv`

## Starter Template Evaluation

### Primary Technology Domain
**Backend API / Integration Middleware** based on project requirements analysis.

### Starter Options Considered
- **Postlight Node + TS Starter**: High quality, but includes CI/CD and linting rules that might be friction for a 1-day spike.
- **oclif (CLI Framework)**: Great if we want a CLI tool, but overkill for a background sync engine.
- **Minimal Node + TypeScript (Manual Init)**: Best for this specific spike to maintain "Ruthless Simplicity."

### Selected Starter: Minimal Node-TS Baseline

**Rationale for Selection:**
The spike requires minimal ceremony. A manual initialization allows us to focus entirely on the `node-ical` and `asana` integration logic without fighting boilerplate configurations.

**Initialization Command:**

```bash
# Manual setup for ruthless simplicity
npm init -y && npm install -g typescript ts-node && tsc --init
npm install axios node-ical dotenv
npm install --save-dev @types/node @types/axios
```

### Architectural Decisions Provided by Starter

**Language & Runtime:**
- **Node.js (v20+)** for stability.
- **TypeScript 5.x** for type-safe iCal parsing.

**Build Tooling:**
- `ts-node` for rapid development/testing.
- `tsc` for production transpilation.

**Code Organization:**
- `/src` for all logic.
- `.env` for Asana PAT and GCal URLs.
- `journal.csv` local file for stateless history.
