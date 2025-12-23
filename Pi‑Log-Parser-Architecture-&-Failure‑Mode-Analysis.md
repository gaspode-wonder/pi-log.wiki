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
CPS,<cps>,CPM,<cpm>,uSv/hr,<usv>,<mode>

Example:

```bash
CPS,2,CPM,15,uSv/hr,0.08,SLOW
```

Where:

- CPS = counts per second (int)  
- CPM = counts per minute (int)  
- uSv/hr = microsieverts per hour (float)  
- mode = one of SLOW, FAST, INST  

This is the ideal case.

---

## 3. Real‑World Serial Output Deviations

The actual serial stream includes:

- inconsistent spacing  
- trailing commas  
- partial lines  
- startup banners  
- malformed lines  
- missing fields  
- mode sometimes omitted  
- occasional garbage characters  
- timing‑related truncation  

Examples observed:

```bash
CPS, 2, CPM, 15, uSv/hr, 0.08, SLOW
CPS, 3, CPM, 20, uSv/hr, 0.10
CPS, 5, CPM
CPS,
<blank line>
MightyOhm Geiger Counter v1.0
```

A robust parser must handle all of these without crashing the ingestion loop.

---

## 4. How the Ingestion Loop Uses Parsed Readings

The ingestion loop expects the parser to return **either**:

- a complete dict with keys:  
  `cps`, `cpm`, `usv`, `mode`, `raw`  
- or `None` (meaning “skip this line”)

The ingestion loop does **not** expect partial dicts.

If the parser returns `{}` or a dict missing keys, the ingestion loop will eventually do:

```bash
reading["cps"]
```

and crash with:

```bash
KeyError: 'cps'
```

This was the exact failure mode observed.

---

## 5. How the Original Parser Failed

The original parser:

- split on commas  
- stripped whitespace  
- attempted to extract fields by position  
- returned partial dicts when parsing failed  

This caused:

```bash
process_line failed: 'cps'
```

Because the ingestion loop assumed the parser would never return incomplete data.

This failure cascaded into:

- ingestion loop never inserting a valid reading  
- SQLite schema never being created  
- DB remaining empty  
- LogExp push never firing  

The ingestion loop was running — but it was starved of valid data.

---

## 6. The Hardened Parser (Final Version)

The corrected parser enforces strict validation:

```python
def parse_geiger_csv(line: str):
    """
    Robust parser for MightyOhm Geiger CSV lines.

    Expected format:
        CPS,<cps>,CPM,<cpm>,uSv/hr,<usv>,<mode>

    Returns:
        dict with keys: cps, cpm, usv, mode, raw
        or None if the line is malformed.
    """
    if not line:
        return None

    text = line.strip()
    if not text:
        return None

    parts = [p.strip() for p in text.split(",")]

    # MightyOhm always emits 7 fields when valid
    if len(parts) != 7:
        return None

    try:
        if parts[0] != "CPS":
            return None

        cps = int(parts[1])
        if parts[2] != "CPM":
            return None

        cpm = int(parts[3])
        if parts[4] != "uSv/hr":
            return None

        usv = float(parts[5])
        if usv < 0:
            return None

        mode = parts[6]
        if mode not in ("SLOW", "FAST", "INST"):
            return None

        return {
            "raw": text,
            "cps": cps,
            "cpm": cpm,
            "usv": usv,
            "mode": mode,
        }

    except Exception:
        return None
```

This version:

- never returns partial dicts  
- rejects malformed lines  
- guarantees all required keys exist  
- prevents ingestion loop crashes  
- allows DB schema creation  
- enables stable ingestion  

---

## 7. How to Test the Parser

Quick manual test:

```bash
python3 - << 'EOF'
from app.csv_parser import parse_geiger_csv

tests = [
    "CPS,2,CPM,15,uSv/hr,0.08,SLOW",
    "CPS, 2, CPM, 15, uSv/hr, 0.08, SLOW",
    "CPS,2,CPM,15,uSv/hr,0.08",
    "CPS,2,CPM",
    "",
    "garbage",
]

for t in tests:
    print(t, "→", parse_geiger_csv(t))
EOF
```

Expected:

- first two return dicts  
- all others return `None`  

---

## 8. How the Parser Affects DB Schema Creation

The ingestion loop creates the SQLite schema **only after the first valid reading**.

If the parser never returns a valid dict:

- no schema is created  
- DB remains empty  
- SQLite reports `no such table: readings`  
- ingestion loop appears “broken” even though it’s running  

This was the exact behavior observed during debugging.

---

## 9. Deployment Notes

To avoid “split‑brain” deployments:

- all parser changes must be copied into the Ansible role  
- never patch code directly on the Pi without syncing it back  
- `/opt/pi-log/app` should always be treated as ephemeral  
- the Ansible role is the source of truth  

This ensures reproducibility and prevents regressions.

---

## 10. Summary

The parser is the gatekeeper for the entire ingestion pipeline.  
A single malformed line can’t be allowed to break ingestion, and the ingestion loop must never receive partial data.

The hardened parser:

- handles real‑world serial noise  
- guarantees complete structured readings  
- prevents ingestion crashes  
- enables DB schema creation  
- ensures stable end‑to‑end ingestion  

This document captures the reasoning, the failure modes, and the final design so future maintainers understand exactly why the parser works the way it does.