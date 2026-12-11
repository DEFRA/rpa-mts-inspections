# Validation

Results from the current local working tree. The application targets `net10.0`; this environment has the .NET SDK
11.0.101. No production service or credentials were used.

## Environment

| Item | Value |
|---|---|
| Host | Windows development workstation |
| .NET SDK (`dotnet --version`) | 11.0.101 |
| SQL test service | SQL Server LocalDB `MSSQLLocalDB`, version 17.0.4025.3; running |
| Container tooling | Docker client 29.7.2; Docker Engine was not reachable |
| Source | Branch `02-cloud-readiness`; working tree has uncommitted changes |
| App target | `net10.0` |

## Build and tests

| Check | Command | Result |
|---|---|---|
| Release build | `dotnet build .\RPA.MTSInspections.sln -c Release` | Succeeded, 0 errors, 4 warnings. NU1903 reported the high-severity advisory for `Microsoft.Bcl.Cryptography` 10.0.2 in both projects. |
| Full tests | `dotnet test .\RPA.MTSInspections.sln -c Release --no-build` | 277 total: 266 passed, 11 failed, 0 skipped. The SQL Server provider fixture reached LocalDB, then migration setup failed with SQL Server error 1785: `FK_PlantOptions_Schemes_SchemeId` may cause cycles or multiple cascade paths. |
| Non-SQL tests | `dotnet test .\RPA.MTSInspections.sln -c Release --no-build --filter "Category!=SqlServer"` | 266 passed, 0 failed, 0 skipped. |
| Container image | `docker build -t mts-inspections:local .` | Not run: the Docker client could not connect to `dockerDesktopLinuxEngine`. The Dockerfile currently labels the image title/vendor and parent image only; it does not accept or stamp version, source revision, or build date. |

The 11 SQL Server failures are not LocalDB availability skips: LocalDB was running and the fixture created its scratch
database before the migration failed. See L1 in [known-limitations.md](./known-limitations.md). The NU1903 advisory is
tracked as L6.

## Smoke tests

The app was launched from the Release output in Development with placeholder identity configuration and an
intentionally unreachable SQL endpoint. The host was stopped after the probes.

| # | Smoke test | Result | Evidence |
|---|---|---|---|
| S1 | Start the application and request `/health/live` | Passed | `dotnet .\RPA.MTSInspections\bin\Release\net10.0\RPA.MTSInspections.dll`; ASP.NET Core logged “Application started”; `curl.exe -k` returned HTTP 200 from `/health/live`. |
| S2 | Request `/health/ready` with the isolated SQL endpoint unreachable | Returned expected 503 | `curl.exe -k` returned HTTP 503. This verifies the readiness failure path only; it does not validate SQL connectivity. |
| S3 | Generate the DBA migration script using the schema utility | Passed | `dotnet .\RPA.MTSInspections\bin\Release\net10.0\RPA.MTSInspections.dll --script <temporary .sql file>` wrote 6,770 characters; the generated script contained `Plants` and `__EFMigrationsHistory`. The command used a non-routable placeholder connection setting and generated SQL from migration metadata; it did not connect to a database. The temporary file was deleted. |
| S4 | Exercise an inspection, risk calculation, import, and export through a started app | Not run | No seeded disposable SQL database or test identity was available, and the SQL migration tests currently fail. The unit/HTTP suite is not a substitute for this end-to-end smoke test. |

The observed liveness and readiness results satisfy only a preliminary startup check. The schema-script CLI was
exercised, but no primary inspection workflow was smoke-tested; see L1 and L3.

## Not run here

- Docker image build, image-label verification, registry push, and Azure Container Apps deployment.
- Live Microsoft Entra sign-in, role assignment, and production audit-claim behavior.
- Azure SQL with managed identity, Blob Storage/Key Vault shared Data Protection, and Application Insights ingestion.
- Database-backed business workflows using approved disposable data.
- Browser acceptance in production or other downstream environments.

These checks require the downstream owners and environments listed in [integrations.md](./integrations.md).
