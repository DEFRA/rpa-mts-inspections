# Validation

Results from the working tree at commit `30244db` plus the Dockerfile label change (see L2). The application targets
`net10.0`; this environment has the .NET SDK 11.0.101. No production service or credentials were used.

## Environment

| Item | Value |
|---|---|
| Host | Windows development workstation |
| .NET SDK (`dotnet --version`) | 11.0.101 |
| SQL test service | LocalDB not running (SQL tests skipped); disposable SQL Server 2022 container used for smoke tests |
| Container tooling | Docker 29.10.1; engine reachable |
| Source | Branch `02-cloud-readiness`; uncommitted Dockerfile and handover documents |
| App target | `net10.0` |

## Build and tests

| Check | Command | Result |
|---|---|---|
| Release build | `dotnet build .\RPA.MTSInspections.sln -c Release` | Succeeded, 0 errors, 4 warnings. NU1903 reported the high-severity advisory for `Microsoft.Bcl.Cryptography` 10.0.2 (L6). |
| Full tests | `dotnet test .\RPA.MTSInspections.sln -c Release --no-build` | 277 total: 266 passed, 0 failed, 11 skipped. The 11 SQL Server tests are skipped because the fixture hardcodes LocalDB, which is not running here. An earlier run with LocalDB running failed those 11 with SQL error 1785 (L1). |
| Container image | `docker build -t mts-handover:app --build-arg BUILD_VERSION=<v> --build-arg VCS_REF=$(git rev-parse HEAD) --build-arg BUILD_DATE=<utc> .` | Not built: `dotnet restore` inside the container failed with NU1301 (SSL failure reaching `api.nuget.org`). The Dockerfile now maps the three arguments to `org.opencontainers.image.version`, `revision` and `created`. |
| Version command | Same `docker build` command as above | This is the build command for the delivered commit; images are local and are not rebuilt for the handover. |

## Smoke tests

Run against the Release app (in Development) on a disposable SQL Server 2022 container. A test stand-in host used the
real application services and pipeline but replaced Entra with a handler granting all four roles. The migration was
applied from the `--script` output with one change: `FK_PlantOptions_Schemes_SchemeId` set to `NO ACTION` (see L1).
The repository was not changed for the test.

| # | Smoke test | Result | Evidence |
|---|---|---|---|
| S1 | `/health/live` | Passed | HTTP 200. |
| S2 | `/health/ready` with SQL unreachable | Expected 503 | Readiness failure path only. |
| S3 | DBA script via `--script` | Passed | Wrote the script; no database connection. |
| S4 | `--migrate` on a clean SQL Server 2022 | **Failed** | SQL error 1785 on `FK_PlantOptions_Schemes_SchemeId` (L1). |
| S5 | Page loads: `/`, `/Plant`, `/Export`, `/Admin`, `/Admin/Plants`, `/Admin/AdminIndex`, `/Admin/SccOptions`, `/Admin/BlsOptions` | Passed | HTTP 200 each. |
| S6 | Create plant (`POST /Admin/Create`) | Passed | 302 to `/Admin/Plants`; the plant is listed. |
| S7 | All 16 CSV exports (`POST /Export/ExportCSV`, options 1–16) | Passed | HTTP 200, `text/csv`, on a database with seeded SCC criteria. |
| S8 | Save an SCC inspection (`POST /Scheme/SCCSchemePost`), the primary function | **Failed** | HTTP 500: `NullReferenceException` at `SchemeController.cs` line 1685, because `Option.Criteria` is null (L7). No risk score or audit row was written. |
| S9 | BLS/BCC/PCG scheme Details pages | Failed (data) | HTTP 500: no criteria were seeded for those schemes (L8). |
| S10 | Bulk import (`/Export/_ImportPartial`) | Not run | Needs an xlsx file and is destructive. |

No inspection could be saved, so risk calculation was not demonstrated. See L1, L7 and L8.

## Not run here

- Image build, image-label verification, registry push, and Azure Container Apps deployment.
- Live Microsoft Entra sign-in, role assignment, and production audit-claim behavior.
- Azure SQL with managed identity, Blob Storage/Key Vault shared Data Protection, and Application Insights ingestion.
- Bulk import, risk calculation and recalculate.
- Browser acceptance in production or other downstream environments.

These checks require the downstream owners and environments listed in [integrations.md](./integrations.md).
