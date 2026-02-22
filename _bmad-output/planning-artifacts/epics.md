---
stepsCompleted: [1, 2, 3, 4]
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

## Epic 2: Core Task Reconciliation & Ghost Tasks

The "Brain" of the project. This enables users to see their calendar events as tasks in Asana with full CRUD support using the iCal UID.

### Story 2.1: Asana Adapter & External-ID Anchor

As a Developer,
I want to implement an Asana adapter that fetches existing tasks and creates new ones with a unique `external_id`,
So that I can identify which tasks belong to the sync.

**Acceptance Criteria:**

- **Given** a valid Asana PAT and Project GID in `.env`
- **When** I call the Asana adapter `fetchTasks` method
- **Then** it returns all tasks in the project including their `external_id` (UID)
- **And** when I call `createTask`, it creates a new task with the iCal UID in the `external_id` field.

### Story 2.2: The "Smart Diff" Reconciliation Loop

As a Sync Engine,
I want to compare the fresh iCal feed against existing Asana tasks to identify New, Updated, and Missing entries,
So that I can execute the correct CRUD operations.

**Acceptance Criteria:**

- **Given** an array of iCal events and an array of existing Asana tasks
- **When** the reconciliation engine runs
- **Then** it identifies UIDs in iCal but not in Asana as **NEW** (Create)
- **And** it identifies UIDs in Asana but not in iCal as **MISSING** (Delete)
- **And** it identifies UIDs in both as **EXISTING**, checking for secondary property changes (Update).

### Story 2.3: Operational Journaling & Delta Reporting

As a System Administrator,
I want every reconciliation action to be logged to a local `journal.csv`,
So that I can audit and debug the sync operations.

**Acceptance Criteria:**

- **Given** a finished reconciliation cycle
- **When** any Create/Update/Delete action occurs
- **Then** a row is appended to `journal.csv` containing `Timestamp`, `UID`, `Action`, and `Result` (Success/Fail)
- **And** the total count of changes is printed to the console as a summary.

## Epic 3: Hardening & Drift Protection

Adds the "Safety Gates" and manual override handling. This enables users to trust the automation at scale and maintain manual control in Asana.

### Story 3.1: Bulk Deletion Safety Gate

As a System Administrator,
I want the sync loop to halt if a large percentage of tasks would be deleted,
So that a partial iCal feed fetch doesn't accidentally purge my Asana project.

**Acceptance Criteria:**

- **Given** a reconciliation result that identifies **Delete** actions
- **When** the number of deletions exceeds the configured threshold (e.g., 50% of the project)
- **Then** the sync engine halts BEFORE calling the Asana API
- **And** a "Safety Threshold Breached" error is logged to `journal.csv`.

### Story 3.2: Manual Override (Drift) Protection

As an Asana User,
I want to be able to mark a task as "Manual" so the sync engine stops updating it,
So that I can refine calendar events in Asana without my changes being overwritten.

**Acceptance Criteria:**

- **Given** an Asana task with a `Sync-Status` custom field set to "Manual"
- **When** the sync engine identifies an **Update** or **Delete** action for that UID
- **Then** the engine skips the operation for that specific task
- **And** the skip is logged to `journal.csv` as "Manual Override Detected."

### Story 3.3: Production Build & Cron Preparation

As a Developer,
I want to package the sync engine for unattended execution,
So that it can run on a schedule without manual intervention.

**Acceptance Criteria:**

- **Given** a completed and tested sync engine
- **When** I run the production build command (`tsc`)
- **Then** the source is transpiled to a clean `dist/` directory
- **And** I can execute the entry point using `node dist/main.js`
- **And** the script uses environment variables from the system or a production `.env`.
