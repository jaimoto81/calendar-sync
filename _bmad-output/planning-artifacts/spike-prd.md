# Spike PRD: calenadr-sync (MVP Wedge)

## Overview
A lightweight "Spike" implementation to prove the core "Ghost Task" value proposition. This document serves as the functional baseline for architectural decisions in lieu of a full PRD.

## Target User
Engineering Managers (EMs) who need to see team availability in Asana without manual data entry.

## Core Requirements (Spike Scope)
1. **iCal/ICS Fetching**: Fetch calendar events via a public or secret GCal iCal URL (`.ics`).
2. **Asana Sync (CRUD)**:
   - **Create**: New iCal events appear in a designated Asana project.
   - **Update**: Changing iCal event dates/titles (detected via UID) updates the Asana task.
   - **Delete**: Removing an event from the iCal feed removes (or completes) the Asana task.
3. **Stateless Mapping**: Store the iCal `UID` directly on the Asana task (e.g., `external_id`) to avoid an external database.
4. **Sync Journal**: Log every sync operation (Timestamp, EventID, Action, Result) to a local `journal.csv`.

## Technical Constraints (Spike)
- **Auth**: Use Asana Personal Access Token (PAT). No GCal API credentials needed (public/secret URLs only).
- **Platform**: Node.js (TypeScript preferred).
- **Storage**: CSV for journal; Asana for state.
