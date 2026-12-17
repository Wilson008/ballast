# Ballast evidence format (draft 0.1)

> Draft for discussion. Field names will change. Comments welcome via issues.

## Why build on SARIF

[SARIF 2.1.0](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html) is the OASIS standard for static-analysis results. It already records findings, locations, suppressions with justifications, and comparison against a baseline. Ballast does not replace any of that.

Ballast adds the **audit trail around each finding**, stored in SARIF's standard `properties` bag so that existing SARIF tools can still read the file:

| Field | What it records |
|---|---|
| `findingId` | Stable ID that survives across analyzer runs |
| `status` | `open`, `confirmed`, `fixed`, `accepted-risk`, `not-a-defect` |
| `suggestion` | What the local model suggested (priority, reason). Advisory only |
| `decisions[]` | Each human decision: who, when, rationale, and the code revision it refers to |
| `verification[]` | Which checks ran on which revision, and their results (build, tests, sanitizers, re-analysis) |

## Rules

1. **A finding is never deleted.** It can only change status, and every change is a recorded decision.
2. **Only a person closes a finding.** A model suggestion never changes `status`.
3. **Verification is recorded, not claimed.** Passing checks shows which checks ran, not that a fix is correct.
4. **Two levels of review.** A customer can read the trail without the source code. An authorized auditor with the code and build environment can repeat the checks listed in `verification[]`.

## Example

See [`examples/null-deref-fixed.sarif.json`](../examples/null-deref-fixed.sarif.json): one cppcheck finding, the model's suggestion, two human decisions, and four verification checks on the fixing commit. All names and values are illustrative.

## Open questions

- Should decisions be signed (for example, with Git commit signatures)?
- How should findings be matched across analyzer versions when line numbers move?
- Which fields do customers and auditors actually need? This is what the pilot interviews are for.
