# Project Brief: Ubuntu Server Monitoring & Maintenance Tool

## Problem

Personal Ubuntu server health is spread across command-line utilities, system logs, Docker interfaces, and separate monitoring tools. There is no single view for this setup that combines current health, recent trends, container status, and routine maintenance context. This makes changes harder to notice and maintenance less deliberate.

## Solution

Create a self-hosted dashboard that collects core Ubuntu host and Docker signals, presents current and historical health clearly, and supports safe, explainable maintenance workflows. The project should complement established tools where they already work well and add a personal integration and maintenance intelligence layer over time.

## Features

### Initial scope

- Host overview for CPU, memory, storage, network, and temperature where hardware exposes it.
- Docker container status and basic resource information.
- Historical metric snapshots and simple trend views.
- System update visibility and a maintenance checklist or task history.
- Useful links or summaries for relevant logs.
- Clear indication when data is unavailable or stale.

### Future improvements

- Configurable alert thresholds and notifications.
- Explainable recommendations based on metric and log trends.
- Safe, user-confirmed maintenance actions with audit history.
- Remote access with strong authentication and secure transport.
- Additional integrations with existing monitoring tools.

## Technology direction

Proposed direction, subject to an architecture decision:

- A small Python service or agent for collecting metrics using established Linux interfaces and APIs.
- A responsive browser dashboard for visualization and controls.
- Docker Compose for deployment if it keeps setup and upgrades manageable.
- Begin with a lightweight local data store; choose a time-series database only if retention or query needs justify it.
- Keep collection, dashboard, and privileged actions separated. Any action that changes the server should be explicit and auditable.

No framework, database, or deployment design has been finalized.

## Complexity

**Medium to high.** Basic metrics and a dashboard are straightforward; reliable collection, historical storage, Docker integration, secure deployment, alerting, and safe maintenance actions add complexity.

## Effort

**Initial estimate: 3–6 weeks of part-time work** for a useful first version with host metrics, Docker status, a basic dashboard, and limited history. Alerts and maintenance automation should be estimated after a working baseline. This is a planning estimate, not a committed schedule.

## Prerequisites

- Access to an Ubuntu server for development and observation.
- Familiarity with Linux metrics, services, logs, and permissions.
- A supported way to read Docker status if Docker monitoring is included.
- Basic Python and web development knowledge, or willingness to learn.
- A clear security boundary for the service, especially before exposing it remotely.

## Status

**Planning / repository initialized.** The user has an Ubuntu server environment and has explored baseline monitoring options including Cockpit, Beszel, and Kula. No application code or technology decisions are recorded in this repository yet.

## Future improvements

1. Validate which metrics and workflows are missing from existing tools.
2. Define requirements and a least-privilege collection model.
3. Build a local read-only metrics prototype.
4. Add Docker visibility and short-term history.
5. Add alerts and maintenance workflows only after security review and user testing.
