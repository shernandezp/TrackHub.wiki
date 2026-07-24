# User Guide

**User documentation lives in the app.** Open TrackHub and click the **Help** button (?) in the top navigation bar — or press **F1** — to get help for the screen you are on, browse the full topic index, and search all topics, in English or Spanish.

Why it moved: help content now ships with each portal release, so what you read always matches the screens in front of you. The content lives in the frontend repository under `TrackHub/public/help/{en,es}/` — one Markdown topic per screen or feature, per language — and is validated and bundled at build time. See [Frontend](Frontend#contextual-help) for how that pipeline works.

**Do not add user-facing content to this wiki.** It is technical documentation only:

| Section | Pages |
|---|---|
| **Platform** | [Architecture](Architecture) · [Technology](Technology) · [Inter-Service Communication](Inter-Service-Communication) · [Database](Database) · [Security and Identity](Security-and-Identity) · [User Permissions Overview](User-Permissions-Overview) |
| **Services** | [Manager](Manager) · [Telemetry](Telemetry) · [Router](Router) · [Adding a Provider](Adding-a-Provider) · [Geofencing](Geofencing) · [Trip Management](Trip-Management) · [Reporting](Reporting) · [Common Library](Common-Library) · [Frontend](Frontend) |
| **Engineering** | [Deployment and Operations](Deployment-and-Operations) · [Testing Strategy](Testing-Strategy) · [Coding Standards](Coding-Standards) |

Start at **[Home](Home)**.
