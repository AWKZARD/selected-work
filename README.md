# Selected Work — Evans Kakande

Architecture and engineering case studies for selected projects whose source code is private, proprietary, or maintained outside public GitHub.

These documents focus on **system design, implementation trade-offs, verification, and known limitations**. They are not runnable distributions of the private codebases.

## Projects

### [Quantitative Trading & Execution Platform](quantitative-trading-platform/)

**Context:** Personal R&D project developed iteratively for more than two years  
**Technologies:** Python 3.13, multiprocessing, Apache Arrow, shared memory, DuckDB, Parquet, SQLite  
**Engineering focus:** Process-isolated analytics, optimistic shared-memory IPC, specialist decision components, pre-trade risk controls, execution routing, and venue-state reconciliation  
**Verification:** 129 automated tests in the private codebase; the runnable suite and test output are not included in this public repository

[Read the architecture case study →](quantitative-trading-platform/)

---

### [Geolocation-Enabled Ordering Platform](geolocation-ordering-platform/)

**Context:** Mobile-first specialty-food storefront and ordering workflow  
**Technologies:** JavaScript ES6+ modules, browser APIs, Bootstrap, Netlify, Netlify Forms  
**Engineering focus:** Customization-aware cart identity, delivery/pickup state handling, GPS capture with manual fallback, messaging handoff, and best-effort order-initiation logging  
**Verification:** Manual browser and viewport testing; automated unit and end-to-end tests are planned

[Read the architecture case study →](geolocation-ordering-platform/)

## Public Artifact Boundary

This repository contains:

- Architecture summaries and data-flow diagrams
- Engineering decisions and their trade-offs
- Verification scope and known limitations
- Sanitized, standalone illustrations of selected implementation patterns

It does **not** contain client data, credentials, endpoint URLs, proprietary strategy logic, or production configuration.

The sanitized examples illustrate design concepts; they are not presented as drop-in production implementations. In particular, the trading case study makes no numerical latency, live-performance, or profitability claim, and its private test suite cannot be independently reproduced from this repository.

## Contact

**Evans Kakande**  
Full-stack developer working across web platforms, Python systems, automation, and AI-enabled tooling.

[Email](mailto:awkzardx@gmail.com)
````
