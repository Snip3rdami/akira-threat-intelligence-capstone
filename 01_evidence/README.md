# HHS OCR evidence — November 19, 2026 (U.S. Eastern time)

**Source:** [U.S. HHS OCR HIPAA Breach Portal](https://ocrportal.hhs.gov/ocr/breach/breach_report_hip.jsf). Both CSV files are unmodified HTTP response bodies from the official portal's **Export as CSV** control. They are different views of the HIPAA registry. The server assigned both downloads the name `breach_report.csv`; local names distinguish them.

| File | View | HTTP Date (UTC) | Size (bytes) | Data records | SHA-256 of original response body |
|---|---|---|---:|---:|---|
| [ocr_under_investigation.csv](ocr_under_investigation.csv) | Under Investigation | 2026-11-20 00:40:07Z | 89,333 | 695 | `66002f271a85632947d214cf9ca5b33bf0b24480afb1ff517066969087cbe7c4` |
| [ocr_archive.csv](ocr_archive.csv) | Archive | 2026-11-20 00:40:58Z | 5,581,118 | 7,397 | `a343a6405e92903a309a5980796d562362a37542d5c26faba976f8f767daed8e` |

**Reproduce:** Open the link above, or choose **View HIPAA Breach Reports** on the [Breach Portal home page](https://ocrportal.hhs.gov/ocr/breach/breach_frontpage.jsf). Leave filters empty. Export the default **Under Investigation** view using the CSV icon above the results. Select **Archive**, wait for the table to refresh, then export again. The download uses a session-backed form POST on `breach_report_hip.jsf`, not a permanent per-row link. Both responses returned HTTP 200, `text/csv;charset=UTF-8`, attachment `breach_report.csv`. The archive tab response explicitly identified **HIPAA Archive** and displayed 7,397 records. Counts, row ordering and archive placement may change on future retrievals.

**Find the cases:** [selected_rows.csv](selected_rows.csv) contains the complete nine source fields per selected row, including Web Description, with view and one-based CSV **data record** number prepended. Header row is excluded from numbering; embedded line breaks should be handled by a CSV reader. The official CSV writer emits JSF component identifiers for headers 1 and 8; the table on the portal labels them **Name of Covered Entity** and **Business Associate Present**. Only the excerpt substitutes those readable header names. All five cases are unique on (entity, filing date); the archive includes unrelated incidents at some of the same entities.

**Interpretation:** Submission date is not attack onset. A blank narrative is not evidence of no harm. siParadigm’s August 2024 row contains both a structured count of **501** and a narrative count of **24,404**; the excerpt preserves both exactly. The regulator data do not name Akira in any of the selected records.
