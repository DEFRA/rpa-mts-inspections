# RPA MTS Inspections handover evidence

This package records the current evidence against the agreed Definition of Done. It is not a deployment approval or
a claim that the application conforms to WCAG. The work is not yet committed; see criterion 10.

Status values: `Met`, `Met, with open items`, `Not met`.

| # | Criterion | Status | Evidence and notes | Open items |
|---|---|---|---|---|
| 1 | Code modernization | Met, with open items | The `02-cloud-readiness` branch contains the modernized source. Scope and changes are summarized in [the remediation summary](../MTS_Inspections_ACA_Remediation_Summary.md); operating and configuration guidance is in the [operator guide](../operator-guide.md). | See items L1, L5, L7 and L8 |
| 2 | Build validation | Met, with open items | The Release solution build completed with 0 errors and 4 NU1903 warnings. The image build stopped at NuGet restore (NU1301, environment). The migration does not apply to a clean SQL Server (L1). See [validation.md](./validation.md). | See items L1, L2 and L6 |
| 3 | Unit testing | Met, with open items | The full suite ran: 266 passed, 0 failed, 11 skipped. The 11 SQL tests are skipped because LocalDB is not running here; with LocalDB they failed on the migration error (L1). Skipped tests are not passes; see [validation.md](./validation.md). | See item L1 |
| 4 | Functional validation | Not met | Against a real SQL Server, pages, plant creation and all 16 CSV exports worked, but saving an inspection (the primary function) returns HTTP 500 for every scheme, so no risk score is calculated (L7). The migration fails on a clean database (L1). Bulk import and real Entra sign-in were not exercised. See [validation.md](./validation.md). | L1, L3, L7 and L8 |
| 5 | System validation | Met, with open items | The Release application started in Development; `/health/live` returned 200 and `/health/ready` returned 503 against an unreachable SQL endpoint. It also ran against a real SQL Server for the pages above. See [validation.md](./validation.md). | See items L1, L3 and L7 |
| 6 | Dependencies and integrations | Met, with open items | Available dependencies and checks, plus required downstream tests, are listed in [integrations.md](./integrations.md). | See items L3 and L6 |
| 7 | Accessibility | Met, with open items | A full WCAG 2.2 AA assessment (30 states, axe-core 4.14.1, Edge) found 38 of 55 criteria met (69%) and 15 failed. The 69% is a progress measure, not conformance; Entra hosted sign-in is outside the team's control; no screen reader was run. See the [accessibility summary](../accessibility/assessment-summary.md). | See item L4 |
| 8 | Defect handling | Met, with open items | Test findings, accessibility findings, dependency advisory, the migration and save defects, and residual code risks have origins, impacts, and proposed dispositions in [known-limitations.md](./known-limitations.md). | See items L1 to L8 |
| 9 | Handover package | Met, with open items | This package is supplied with the [repository README](../../README.md), [operator guide](../operator-guide.md), [infrastructure guide](../../infra/README.md), and accessibility evidence. | See items L1, L3, L4 and L7 |
| 10 | Version identification | Met | The delivered version is the commit at the tip of the `02-cloud-readiness` branch. The Dockerfile stamps version, revision and created labels from `BUILD_VERSION`, `VCS_REF` and `BUILD_DATE`; the build command is in [validation.md](./validation.md). The commit SHA is quoted in the handover message, not in this package. | None |

## How to use this package

1. Read [validation.md](./validation.md) for commands, results, and what was not run.
2. Use [integrations.md](./integrations.md) as the downstream test list.
3. Use [known-limitations.md](./known-limitations.md) for unresolved risks and proposed dispositions.
