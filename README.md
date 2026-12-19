# Ubuntu Server Monitoring & Maintenance Tool

A personal dashboard for understanding the health of an Ubuntu server and carrying out routine maintenance from one place.

## Problem

Server health information and maintenance tasks are spread across shell commands, logs, Docker tooling, and separate monitoring utilities. This makes it harder to see current health, spot changes over time, and act confidently.

## Proposed solution

Build a self-hosted monitoring and maintenance dashboard that brings key host and Docker signals together with safe, clearly explained maintenance actions. Existing tools such as Cockpit or Beszel can continue to provide their strengths; this project focuses on a personal, integrated view and a gradual maintenance intelligence layer.

## Planned features

- CPU, memory, disk, network, and temperature health overview.
- Docker container status and resource monitoring.
- Historical metrics and basic trend charts.
- System update visibility and maintenance task tracking.
- Logs and actionable health summaries.
- Later: configurable alerts, recommendations, and remote access.

## Technology direction

Initial direction: a lightweight web dashboard with a Python service/agent collecting host metrics and a browser UI. Prefer established Linux interfaces and APIs, keep deployment self-hosted, and use Docker Compose if it simplifies installation. Exact framework, database, and agent boundaries remain to be selected during design.

## Project brief

See [docs/PROJECT.md](docs/PROJECT.md) for the problem, scope, technology direction, complexity, effort, prerequisites, status, and future improvements.

## Current status

Planning and repository initialization. No application code is included yet.
