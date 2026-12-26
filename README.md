<p align="center"><img src="assets/cyber-legends-official-logo.png" alt="Cyber Legends official logo" width="260"></p>

# Access Review Auditor

Audit user access review completion, stale accounts and segregation of duties.

Part of the Cyber Legends GitHub expansion (audits). Offline, Python 3.10+,
standard library only. No network calls, no telemetry, no data leaves your machine.

![Workflow](assets/workflow.svg)

## Quick start

```bash
python3 src/access_review_auditor.py --input examples/sample.json
python3 src/access_review_auditor.py --input examples/failing.json --fail-under 90
python3 -m unittest discover -s tests -v
```

## Checks

| Field | Expected | Severity | Finding |
|---|---|---|---|
| `review_completion_pct` | >= `95` | high | Access review incomplete |
| `stale_accounts` | == `0` | high | Stale accounts present |
| `orphaned_accounts` | == `0` | critical | Orphaned accounts present |
| `sod_violations` | == `0` | critical | Segregation-of-duties violations |
| `review_age_days` | <= `90` | medium | Access review overdue |

## Output

JSON with `score` (0-100), `grade` (`pass` >= 90, `review` >= 70, else `fail`),
`checks`, `passed`, and `findings` (field, severity, message, expected, actual).
Missing fields fail their check rather than being silently skipped.

## Examples

- `examples/sample.json` - passing evidence
- `examples/failing.json` - one control missing, for CI gate testing

## Limitations

This tool checks the evidence values you supply; it does not collect evidence
from live systems and is not legal, audit or compliance advice. Verify findings
against your own policies and qualified reviewers before acting.

## License and security

MIT - see [LICENSE](LICENSE). Vulnerability reporting: [SECURITY.md](SECURITY.md).

Cyber Legends, Lahore - https://cyberlegends.org - info@cyberlegends.org
Imagin The Possibility
