# ClubAnalytics — Portable Encrypted Excel Analytics Suite

> **Repository Type:** Architecture Showcase *(Production source code kept private).*

**ClubAnalytics** is a zero-cloud, single-executable Windows analytics application engineered for financial and operational teams working with password-protected multi-sheet Excel workbooks. It parses, audits, and visualizes sensitive reports completely offline inside a local browser dashboard.

![ClubAnalytics Architecture](assets/club-analytics-architecture.png)

---

## Problem Solved

Operators needed fast interactive KPI dashboards and automated anomaly audits across large password-protected Excel reports (up to 60 MB), **without ever uploading confidential financial files to external cloud servers**.

---

## System Architecture

```mermaid
flowchart LR
    A["Password-Protected .xlsx\n(Up to 60 MB)"] --> B["In-Memory Decryption Layer\n(Zero Temp Disk Writes)"]
    B --> C["Workbook Parser & Auditor\n(Validation & Anomaly Checks)"]
    C --> D["Analytics Aggregator\n(KPI & Metric Payload)"]
    D --> E["Local ThreadingHTTPServer\n(127.0.0.1 Ephemeral Port)"]
    E --> F["Interactive Local Web Dashboard\n(Auto-Launched in Browser)"]
```

---

## Engineering Highlights

- **Privacy-First In-Memory Processing:** Decrypts and parses password-protected Excel files strictly in memory — zero cloud uploads, zero unencrypted temp files left on disk.
- **Automated Workbook Auditing:** Dedicated audit module validates sheet structure, catches corrupted/missing records, and flags numerical anomalies before aggregation.
- **Single-File Portable Distribution:** Packaged via PyInstaller (`--onefile`) with embedded static UI assets and automatic local browser launch — non-technical staff double-click one `.exe` with zero Python installation required.
- **Hardened Local Server:** Strict upload size cap (`60 MB`), canonicalized static resource resolution (`os.path.realpath`), and structured error handling for invalid passwords or unsupported formats.

---

## Tech Stack

- **Core:** Python 3.12 (`ThreadingHTTPServer`, `typing`, in-memory Excel decryption & parsing)
- **Testing & Packaging:** `pytest`, PyInstaller (`--onefile` Windows executable)
- **Frontend:** Lightweight local HTML/CSS/JS interactive analytics dashboard
