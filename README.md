<p align="center">
  <img src="assets/banner.svg" alt="Browser Forensics Artifact Integrity Checker banner" width="1280">
</p>

<h1 align="center">Browser Forensics Artifact Integrity Checker</h1>

<p align="center"><strong>Check declared browser-forensic collections for profile preservation, hash verification, timezone handling, tool validation and export completeness. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Browser history is evidence. Treat it that way. This tool turns a declared browser collection posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: digital forensics.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 browser_forensics_artifact_integrity_checker.py examples/sample-hardened.json
python3 browser_forensics_artifact_integrity_checker.py examples/sample-exposed.json --format json
python3 browser_forensics_artifact_integrity_checker.py examples/sample-critical.json --format csv --output report.csv
python3 browser_forensics_artifact_integrity_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "collections": [
    {"id": "browser-collection-1", "criticality": "critical",
     "profile_copied_forensically": true, "hashes_verified": false}
  ]
}
```

Each browser collection declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `profile_copied_forensically` | critical | 20 | Profile not copied forensically |
| `hashes_verified` | critical | 18 | Artifact hashes not verified |
| `sqlite_wal_included` | high | 14 | SQLite WAL files not included |
| `timezone_basis_documented` | high | 12 | Timezone basis not documented |
| `tool_validated` | high | 12 | Parsing tool not validated |
| `private_browsing_gaps_noted` | medium | 10 | Private-browsing gaps not noted |
| `exports_preserved_raw` | medium | 8 | Raw exports not preserved |
| `analyst_notes_signed` | low | 6 | Analyst notes not signed |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
