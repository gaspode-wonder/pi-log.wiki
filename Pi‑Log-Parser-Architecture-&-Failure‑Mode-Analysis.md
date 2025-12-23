# Pi‑Log Parser Architecture & Failure‑Mode Analysis
### Why the parser matters, what went wrong, and how the hardened version fixes it

## 1. Overview

The MightyOhm Geiger counter emits a CSV‑like serial stream that looks simple at first glance, but in practice is noisy, inconsistent, and occasionally malformed. The ingestion loop depends on this stream to produce structured readings that are written to SQLite and optionally pushed to LogExp.

This document explains:

- the expected CSV format  
- the real‑world deviations  
- how the ingestion loop depends on the parser  
- why the original parser caused ingestion failures  
- how the hardened parser works  
- how to test and maintain it going forward  

This is the definitive reference for future maintainers.

---

## 2. Expected MightyOhm CSV Format

The device’s intended output format is:

