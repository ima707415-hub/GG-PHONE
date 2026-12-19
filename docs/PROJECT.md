# GG PHONE — Project Overview

**Creator:** 777GDONLINE  
**Project version:** 2.0

GG PHONE is a modular smartphone ecosystem. This repository is the central home for its apps, operating-system concepts, accounts, cloud services, store, device families, accessories, design assets, security, backend, and tests.

## Repository principles
- Keep each component in its matching directory.
- Document interfaces and dependencies before integrating components.
- Treat privacy, security, accessibility, and reliability as core requirements.
- Do not store credentials, private keys, personal data, or production secrets in Git.
- Mark unfinished features clearly as planned or experimental.

## Main areas
- `apps/`: user-facing applications.
- `system/`: GG OS and system experience.
- `account/`, `cloud/`: identity, recovery, storage, and synchronization.
- `store/`: developer tools, management panel, and app review.
- `devices/`, `accessories/`, `services/`: product families and services.
- `design/`: visual identity, interface, and prototypes.
- `security/`, `backend/`, `tests/`: platform foundations and quality.

See [ROADMAP.md](ROADMAP.md) and [GG_OS.md](GG_OS.md) for planning details.
