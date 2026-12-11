# Developer guide

This guide describes the checked-in implementation of RPA MTS Inspections for developers maintaining the
application after its move to ASP.NET Core/.NET 10 and Azure-oriented hosting. It is not a deployment approval or
production-readiness statement.

Start with [the repository README](../README.md) for build, test, configuration and local-running commands, and with
[the operator guide](./operator-guide.md) for Entra, deployment, schema release and support procedures. The
[remediation summary](./MTS_Inspections_ACA_Remediation_Summary.md), [readiness assessment](./MTS_Inspections_ACA_Readiness_Assessment.md)
and [peer review](./peer-review.md) record the migration evidence and remaining decisions. The handover index,
[validation report](./handover/validation.md), [known limitations](./handover/known-limitations.md) and
[integration evidence](./handover/integrations.md) are the current source for residual risks.

## What changed

| Area | Current implementation | Maintenance implication |
|---|---|---|
| Runtime and UI | ASP.NET Core MVC and Razor Pages target .NET 10. The solution is [RPA.MTSInspections.sln](../RPA.MTSInspections.sln). | Change the MVC controller or Razor Page together with its view, view model or page model. Legacy MVC routes remain available. |
| Data access | EF Core 10 with SQL Server and a regenerated EF Core `InitialCreate` migration replaces EF6 runtime data access. EF Core is configured in [MTSInspectionsContext.cs](../RPA.MTSInspections/DAL/MTSInspectionsContext.cs). | Use the EF Core context and migrations for data access. The schema is no longer created or altered by normal web startup. |
| Authentication | Microsoft Identity Web performs Entra authorization-code sign-in with PKCE. A secure `__Host-Mts.Auth` cookie replaces Windows/IIS Negotiate sign-in. | Maintain configuration and claims in [ApplicationServices.cs](../RPA.MTSInspections/Services/ApplicationServices.cs); do not restore Windows or anonymous production access. |
| Authorization | Entra app-role values in the `roles` claim map to named policies and a shared `RoleAccess` service. | Keep [MtsRoles.cs](../RPA.MTSInspections/Services/MtsRoles.cs), controllers and views aligned; role assignments are external to the app. |
| Audit identity | `IUser` and [AuditIdentity.cs](../RPA.MTSInspections/Services/AuditIdentity.cs) read exactly one configured claim and retain the legacy lowercase/`earth\`/`m0` formatting. | A missing, duplicated or blank audit claim rejects sign-in; there is no `Identity.Name` fallback. |
| Upload and export | Bulk workbook input is read from the request stream, and CSV output is preserved for downstream consumers. | Workbook and export limits and behavior are part of the application contract; see [ExportService.cs](../RPA.MTSInspections/SL/ExportService.cs). |
| Hosting | A non-root Linux container on port 8080 serves liveness/readiness endpoints and uses a non-root, permission-restricted filesystem. | Deploy the rebuilt image and release the schema separately. The [Dockerfile](../Dockerfile) and [azure-pipelines.yml](../azure-pipelines.yml) are offline-authored delivery assets, not proof of deployment. |
| Database configuration | SQL Server uses Microsoft.Data.SqlClient, Azure SQL retry handling and an externally supplied connection string. | Do not commit credentials or re-enable startup schema creation outside Development. |

The migration did **not** deploy to Azure or verify a live tenant: the remediation summary explicitly records that
Entra, Azure SQL, key-ring, telemetry and deployment acceptance are still downstream work.

## Where to work

Paths are relative to the repository root.

| Location | Responsibility |
|---|---|
| [RPA.MTSInspections/Program.cs](../RPA.MTSInspections/Program.cs) | Host startup, migration commands, middleware order, localization, static files, health routes and MVC/Razor route mapping. |
| [RPA.MTSInspections/Services/ApplicationServices.cs](../RPA.MTSInspections/Services/ApplicationServices.cs) | Fail-fast configuration validation, Entra authentication, cookies, role policies, EF Core registration and health checks. |
| [RPA.MTSInspections/Services/MtsRoles.cs](../RPA.MTSInspections/Services/MtsRoles.cs) | Four app-role options, named policies and the shared role-capability checks used by server and views. |
| [RPA.MTSInspections/Services/AuditIdentity.cs](../RPA.MTSInspections/Services/AuditIdentity.cs) | The configured audit actor claim and legacy name normalization. |
| [RPA.MTSInspections/Services/SharedDataProtection.cs](../RPA.MTSInspections/Services/SharedDataProtection.cs) | Blob and Key Vault-backed shared Data Protection keys. |
| [RPA.MTSInspections/DAL/MTSInspectionsContext.cs](../RPA.MTSInspections/DAL/MTSInspectionsContext.cs) | EF Core entities, table mappings and explicit composite keys. |
| [RPA.MTSInspections/Migrations/](../RPA.MTSInspections/Migrations/) | `InitialCreate`, its designer and the EF Core model snapshot. |
| [RPA.MTSInspections/Services/MigrationCommands.cs](../RPA.MTSInspections/Services/MigrationCommands.cs) | The DBA-facing `--script` and `--migrate` commands that run instead of the web host. |
| [RPA.MTSInspections/Controllers/](../RPA.MTSInspections/Controllers/) | MVC actions for account, export and scheme operations, plus server-side authorization and antiforgery behavior. |
| [RPA.MTSInspections/Pages/](../RPA.MTSInspections/Pages/) | Razor Pages for the home page, plants, administration and export; page routes are retained in `Program.cs`. |
| [RPA.MTSInspections/SL/](../RPA.MTSInspections/SL/) | Application services: audit, criteria, export, plant and scheme operations. |
| [RPA.MTSInspections/Models/](../RPA.MTSInspections/Models/) | Scheme, criteria, option, plant, inspection, risk, audit and join entities. |
| [RPA.MTSInspections/ViewModels/](../RPA.MTSInspections/ViewModels/) | BLS, BCC, PCG and SCC posted-view structures. |
| [RPA.MTSInspections/ViewComponents/](../RPA.MTSInspections/ViewComponents/) | Reusable scheme and criteria/option rendering components. |
| [RPA.MTSInspections.Tests/](../RPA.MTSInspections.Tests/) | NUnit controller, service, model, pipeline, infrastructure and SQL-provider tests. |
| [Database/002_EfCoreBaseline.sql](../Database/002_EfCoreBaseline.sql) | One-time baseline marker for databases already created by the EF6 model. |
| [SCC-Seed-Data.sql](../SCC-Seed-Data.sql) | DBA-supplied SCC seed data; it is not run by the application or migrations. |
| [infra/](../infra/) | Bicep, key bootstrap, database grants and Entra registration assets. |

For business behavior, add or change the service/controller/page model first, then cover the result in the lowest useful test layer. The existing service classes and controllers contain the application rules; views should not be treated as the authorization boundary.

## Startup and configuration

Run locally from the repository root:

```powershell
dotnet restore .\RPA.MTSInspections.sln
dotnet build .\RPA.MTSInspections.sln -c Release --no-restore
dotnet test .\RPA.MTSInspections.sln -c Release --no-build
dotnet run --project .\RPA.MTSInspections
```

Use environment variables with `__` section separators, development user secrets, or key-per-file mounts under
`/run/secrets`; mounted secrets override matching environment values. Required startup values include
`AzureAd__TenantId`, `AzureAd__ClientId`, `AzureAd__ClientSecret`, `Identity__AuditNameClaimType`,
`ConnectionStrings__MTSInspectionsContext`, explicit `AllowedHosts`, the four
`Authorization__Roles__*` values and a valid HTTPS port. The README's [configuration section](../README.md#configuration)
lists the complete setting contract.

Startup registration rejects the obsolete `ConnectionStrings__IDTSecurityConnection`, non-specific Entra tenants,
invalid role values and unsafe SQL configuration. Development may use LocalDB and `ApplyMigrationsOnStartup=true`,
but other environments reject that setting. Normal web startup never creates or alters the schema.

The web host uses en-GB request localization, static files, authentication and authorization, then controller/Razor routes.
`/health/live` checks only process liveness; `/health/ready` runs a bounded SQL `SELECT 1`. The container listens on
HTTP 8080 and redirects normal HTTP routes to HTTPS; probes are exempt from that redirect.

## Authentication, roles and audit

The application uses Microsoft Entra ID as a confidential single-tenant web client. Sign-in is authorization code
with PKCE; the cookie is HTTP-only, Secure, Lax, named `__Host-Mts.Auth`, with a 30-minute sliding lifetime.
Sign-out is an antiforgery-protected POST.

The five relevant policies are implemented from the configurable app-role values:

- `ReadAccess`: `MTS.BasicAccess`; home, plant list and details.
- `SupportOrAdmin`: Support team or Admin; plant administration, audit history and export.
- `AdminOnly`: Admin; criteria/options/weighting, bulk import and all-risk recalculation.
- `SchemeEdit`: Inspector or Admin; BLS, BCC and PCG posts, with server-side field restrictions.
- `SccEdit`: any MTS role; SCC posts.

A fallback authorization policy requires authentication for any endpoint not given a named policy. Roles are flat:
Admin does not imply Basic Access or other roles. Role changes take effect after a new sign-in, and there is no
immediate cookie revocation or absolute session cap.

Audit rows use the configured claim exactly once and non-blank. The current actor formatting lower-cases the value,
removes `earth\`, and replaces `m0` with `m`. A claim such as `preferred_username` may therefore produce an email-style
actor rather than the legacy Windows account name. Details and access procedures are in the
[operator guide](./operator-guide.md#4-entra-setup-roles-and-audit-claim).

## Database schema and migrations

The EF Core model maps the existing-style tables `Audits`, `Plants`, `Schemes`, `Criteria`, `Options`, `PlantOptions`,
`LastInspections` and `RiskScores`. The context preserves explicit composite and key mappings and EF6-era column behavior where
represented, including `datetime` properties on `LastInspections` and `RiskScores`.

The only migration in the repository is `20261127174040_InitialCreate`. It describes the schema produced by the
existing EF6-era model and is also the migration snapshot used for EF Core model comparisons.

- **Existing databases:** run [Database/002_EfCoreBaseline.sql](../Database/002_EfCoreBaseline.sql) once to record
  `InitialCreate` in `__EFMigrationsHistory` without recreating existing tables. Confirm the database's migration history
  before trusting `--migrate`.
- **New or scratch databases:** review an idempotent script first:

  ```powershell
dotnet RPA.MTSInspections.dll --script schema.sql
  ```

  Apply it or run `--migrate` with a schema-capable, approved identity. The pipeline release is an optional DBA-approved
  step and must not use the runtime identity.
- **Runtime database user:** use `db_datareader` and `db_datawriter` only, as in
  [Grant-DatabaseAccess.sql](../infra/Grant-DatabaseAccess.sql).
- **Local Development:** set `ApplyMigrationsOnStartup=true` only on a throw-away database. Normal web startup refuses
  this setting outside Development.

**Open known limitation L1:** `--migrate` fails on a clean SQL Server 2022 with SQL error 1785 on
`FK_PlantOptions_Schemes_SchemeId`, where the regenerated EF Core migration creates a multiple-cascade-path conflict.
The 11 SQL tests are skipped when LocalDB is absent and the migration has not been corrected. This remains open; do
not silently change it here.

**Open known limitation L8:** [SCC-Seed-Data.sql](../SCC-Seed-Data.sql) hardcodes SchemeId
`713F8428-1D21-4072-9739-3FC31A6C90B6`, while the migration seeds no `Schemes` rows. It can therefore fail FK checks,
and no criteria are supplied for BLS, BCC or PCG, for which Details pages can return HTTP 500. This seed mismatch remains open.

The migration and seed defects are recorded in [known-limitations.md](./handover/known-limitations.md) rather than fixed in this guide.

## Open SchemeService limitation

**Open known limitation L7:** `SchemeService.CreateNewPlantOption` loads `Option` without
`Include(Criteria)`. Saving an inspection can then read `newThru.Option.Criteria.Name` and reach a null navigation in
[SchemeController.cs](../RPA.MTSInspections/Controllers/SchemeController.cs), producing HTTP 500 and preventing the risk
score and audit row from being written. This is an open limitation: do not change or characterize it as fixed.

## Tests and verification boundaries

The latest handover validation run reports **277 tests: 266 passed, 0 failed and 11 skipped**. Eleven tests in
`SqlServerProviderTests` are in the `[Category("SqlServer")]` fixture and call LocalDB. If LocalDB is not running, the
fixture ignores/skips them, so a skipped suite is not SQL verification.

The test project covers mocked EF Core/provider behavior, MVC and Razor pipeline behavior, authorization, field
permissions, audit identity, configuration, upload/export behavior, the 16 frozen golden CSV files and characterization
of risk calculations. It does not by itself prove:

- a real Entra sign-in or role issuance;
- Azure SQL with managed identity;
- Blob/Key Vault shared Data Protection, key rotation or multi-revision cookie/antiforgery behavior;
- telemetry ingestion;
- Azure Container Apps deployment or a real container build;
- bulk-import acceptance against production-sized files;
- browser/WCAG acceptance or real-browser visual behavior.

SQL tests prove Microsoft.Data.SqlClient and EF Core provider behavior only against the available database. Azure SQL
and migration-cascade behavior require the downstream DBA and platform checks in
[handover/validation.md](./handover/validation.md) and [handover/integrations.md](./handover/integrations.md).

Run the non-SQL suite when LocalDB is unavailable:

```powershell
dotnet test .\RPA.MTSInspections.sln -c Release --filter "Category!=SqlServer"
```

Use `Category=SqlServer` only on a machine or agent with the named LocalDB instance available.

## Compatibility cautions

- A signed-in user without a required role receives HTTP 403; an unsafe POST without antiforgery receives HTTP 400.
- The all-risk recalculation is now POST/Admin-only, and saving a scheme recalculates the scheme in the same POST instead of a separate GET flow.
- Inspector and non-Admin field restrictions are enforced server-side; HTML-disabled controls are not an authorization boundary.
- Bulk import is destructive at the row level with no transaction covering rows already saved. It writes no workbook to disk.
- The 16 CSV exports preserve CRLF line endings and en-GB dates. PCG exports 11 and 12 have a retained filter mismatch relative to their labels.
- MVC routes such as the old `_OptionPartial`, `_WeightingScore`, `_RiskScorePartial`, `_SchemeEditPartial` and `_Errors` child actions do not have standalone routes; migrated code uses views/components instead.
- Static assets are served from Linux and names are case-sensitive; preserve [Client-Libraries.md](./Client-Libraries.md) and the asset test guidance.
- The bulk importer accepts `.xlsx` through ExcelDataReader and is bounded by `Upload__MaxFileBytes` and `Upload__MaxRowsPerSheet`.
- Lists and exports can materialise full result sets before paging; production-sized performance remains unmeasured.

## Retained legacy choices

The migration retained several existing choices deliberately or because they were outside the remediation scope:

- EF6-era table/schema behavior and explicit EF Core mappings, rather than redesigning the database.
- MVC conventions and the original page/controller routes, plus legacy route additions for `/`, `/Home`, `/Plant`, `/Export` and `/Admin`.
- Existing risk-score and export behavior, including the SCC weighting characterization and the PCG 11/12 filter mismatch.
- EF Core `ChangeTracker.AutoDetectChangesEnabled = false` and explicit `SetModified` updates inherited from the legacy update style.
- Legacy audit timestamp/type and actor-format behavior, although the source claim is now Entra-controlled.
- jQuery 3.7.1, Bootstrap 3.4.1, jquery-validation 1.19.5 and bootstrap-datepicker 1.10.0 replace older shipped copies, but old browser support is not complete: `modernizr-2.8.3.js` and `respond.js` remain unchanged.
- The `Hind` font is now self-hosted and no longer uses Google Fonts; Font Awesome's unused CDN link was removed. See [Client-Libraries.md](./Client-Libraries.md).
- Direct entity binding and the existing audit-label/over-posting risks remain open code risks; they are documented in the [remediation summary](./MTS_Inspections_ACA_Remediation_Summary.md).

Before adding a framework/library upgrade or changing output, confirm the compatibility cautions and existing tests. The
current package and the handover evidence are sufficient for maintenance, but not a substitute for owner approval or
live downstream verification.