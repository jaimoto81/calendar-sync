---
stepsCompleted: [1, 2]
inputDocuments: 
  - _bmad-output/planning-artifacts/spike-prd.md
  - _bmad-output/planning-artifacts/architecture.md
---

# calenadr-sync - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for calenadr-sync, decomposing the requirements from the PRD, UX Design if it exists, and Architecture requirements into implementable stories.

## Requirements Inventory

### Functional Requirements

FR1: Fetch calendar events via a public or secret Google Calendar iCal URL (.ics).
FR2: Automatically create new Asana tasks in a designated project for each newly detected iCal event.
FR3: Update existing Asana tasks when iCal event dates or titles change (detected via unique UID).
FR4: Remove (or mark as complete) Asana tasks when their corresponding event is removed from the iCal feed.
FR5: Store the iCal UID directly on the Asana task's external_id for stateless reconciliation.
FR6: Log every sync operation (Timestamp, EventID, Action, Result) to a local journal.csv.

### NonFunctional Requirements

NFR1: Authenticate with Asana using a Personal Access Token (PAT).
NFR2: Ensure no Google Calendar API credentials or OAuth setup is required (Secret URL only).
NFR3: Implement the solution using Node.js and TypeScript.
NFR4: Maintain a stateless architecture, using Asana as the primary state store.

### Additional Requirements

- Starter Template: Initialize with a Minimal Node-TS Baseline (Manual npm init + tsc --init).
- Reconciliation Safety Gates: Implement a threshold check; if the sync would delete >50% of tasks, halt and log a warning to prevent "nuclear" accidental deletions.
- Drift Protection: Before updating a task, check an Asana custom field (sync-status) to respect manual user overrides.
- Implementation Patterns: Use kebab-case for file naming and camelCase for internal logic.

### FR Coverage Map

- **FR1 (ICS Fetching)**: Epic 1 - Ingest GCal via secret URL.
- **FR2 (Task Creation)**: Epic 2 - Initial sync from feed to Asana.
- **FR3 (Task Updates)**: Epic 2 - Reconcile changes in feed to Asana.
- **FR4 (Task Deletion)**: Epic 2 - Reconcile removal from feed to Asana.
- **FR5 (Stateless Anchor)**: Epic 2 - Primary key mapping via `external_id`.
- **FR6 (Journaling)**: Epic 1 (Infrastructure) & Epic 2+3 (Operational logging).

## Epic List

### Epic 1: Minimal Infrastructure & Calendar Ingestion
Establish the project foundation and the ability to fetch calendar data. This enables the core value of "Connecting the Source."
**FRs covered:** FR1, FR6 (logging baseline), and "Starter Template" additional requirement.

### Epic 2: Core Task Reconciliation & Ghost Tasks
The "Brain" of the project. This enables users to see their calendar events as tasks in Asana with full CRUD support using the iCal UID.
**FRs covered:** FR2, FR3, FR4, FR5, FR6.

### Epic 3: Hardening & Drift Protection
Adds the "Safety Gates" and manual override handling. This enables users to trust the automation at scale and maintain manual control in Asana.
**FRs covered:** FR6 (full audit), "Safety Gates" and "Drift Protection" additional requirements.

## Epic 1: Minimal Infrastructure & Calendar Ingestion

Establish the project foundation and the ability to fetch calendar data. This enables the core value of "Connecting the Source."

### Story 1.1: Project Initialization & Environment Setup

As a Developer,
I want to initialize the Node.js TypeScript environment with essential sync dependencies,
So that I can begin building the sync engine with a consistent baseline.

**Acceptance Criteria:**

- **Given** a new project directory
- **When** I run the initialization manual setup command
- **Then** a `package.json`, `tsconfig.json`, and `.env` file are created
- **And** `axios`, `node-ical`, and `dotenv` are installed as dependencies
- **And** `ts-node` and `@types/node` are installed as dev dependencies.

### Story 1.2: iCal Feed Fetching & Validation

As a Developer,
I want to fetch a remote `.ics` file from a GCal secret URL and validate its structure,
So that I can ensure the source data is readable and valid.

**Acceptance Criteria:**

- **Given** a valid GCal secret iCal URL in `.env`
- **When** I execute the fetcher component
- **Then** the remote `.ics` content is retrieved via `axios`
- **And** the content is validated to contain a valid `VCALENDAR` header
- **And** any fetch errors are caught and logged to `journal.csv`.

### Story 1.3: Asynchronous ICS Parsing & UID Extraction

As a Developer,
I want to parse the fetched ICS content asynchronously to extract event UIDs and core properties,
So that I have a clean internal data structure for reconciliation.

**Acceptance Criteria:**

- **Given** raw ICS content from an iCal feed
- **When** I run the `node-ical` async parser
- **Then** an array of event objects is returned
- **And** each object contains at least a `UID`, `summary` (title), `start` (date), and `end` (date)
- **And** all properties are mapped to an internal `camelCase` interface.
