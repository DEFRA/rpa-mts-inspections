# Accessibility assessment summary

## Result and scope

The application **does not conform to WCAG 2.2 Level AA** on the evidence assessed. The application-owned web area
met 38 of 55 criteria (69%): 22 pass, 15 fail, 16 not applicable, and 2 not tested. The 69% is a progress measure
for this sample, not a conformance claim; WCAG conformance is all or nothing, and 15 failed criteria prevent a claim.

Thirty states were browser-scanned (axe-core 4.14.1, Microsoft Edge 159) on a local Development host backed by a
disposable SQL Server. The host used a test stand-in that signs every request in with all four roles, replacing
Microsoft Entra. The Entra hosted identity area is outside the application team's control; all 55 criteria there are
not tested, and the service owner should review a current Entra accessibility conformance report with Microsoft.

## Failed criteria and recorded fixes

| Issue | Criteria | Finding and recommended disposition | Owner decision |
|---|---|---|---|
| A11Y-07 | 2.1.1 | The Import file input is `display:none`, so it is not keyboard reachable. Make the input focusable or add a button. | No |
| A11Y-08 | 2.1.1, 2.4.3, 2.4.11, 4.1.2 | The Export upload-success modal lacks `tabindex`, `role="dialog"`, `aria-modal` and a name; focus stays behind it. Add dialog semantics and move focus in. | No |
| A11Y-06 | 1.3.1, 3.3.2, 4.1.2 | The search box and export, audit and Criteria selects are unlabelled; the Scheme and Active labels use wrong ids. Add labels and correct `for` ids. | No |
| A11Y-01 | 1.1.1, 2.4.4, 4.1.2 | The Home icon link has no accessible name in all 30 states. Add `aria-label="Home"` and hide the icon. | No |
| A11Y-12 | 2.4.3 | The SCC form has positive `tabindex` values. Remove them. | No |
| A11Y-09 | 4.1.2 | The accordion trigger lacks `aria-expanded`. Put it on the trigger. | No |
| A11Y-14 | 1.3.1 | The plant list table has a two-row header with empty `th` cells. Use one header row with `scope`. | No |
| A11Y-03 | 1.4.11 | Focus indicators measure 1.2:1 to 1.64:1. Use a `#ffbf47` outline on dark backgrounds (9.69:1 on `#222`). | Yes (look) |
| A11Y-10 | 1.4.11 | Input borders `#ccc` measure 1.61:1. Use `#767676` (4.54:1). | Yes (look) |
| A11Y-13 | 1.4.3 | Error text `#ff0000` measures 4.00:1. Use `#d4351c` (4.86:1). Judged from `_Errors.cshtml` because the error state could not be rendered (scheme save returns HTTP 500, see L7). | No |
| A11Y-11 | 2.5.8 | The Back link (28×23 px) and Active checkbox (13×13 px) targets are below 24 px with spacing. Enlarge them. | No |
| A11Y-02 | 1.4.4 | `maximum-scale=1` blocks zoom. Remove it. | No |
| A11Y-04 | 2.4.2, 2.4.6 | Every page is titled “MTS Risk Analysis”. Give each page a unique title and descriptive heading. | Yes (wording) |
| A11Y-05 | 2.2.1 | The 30-minute sliding session has no warning or extension. Agree behavior with security and product owners. | Yes (security) |

These are assessor recommendations, not completed fixes. Detailed evidence, affected states, impact, and issue notes are
in [the WCAG assessment](./wcag-assessment.json) and [the full HTML report](./wcag-2.2-report.html).

## Limitations and other areas

- No screen-reader, voice-control, or speech-input testing was performed. Criterion 4.1.3 (status messages) and 3.3.4
  (error prevention) are not tested.
- Microsoft Edge was the only browser used. The stand-in host grants all four roles, so role-specific differences were
  not checked.
- Scheme save returns HTTP 500 (L7), so validation and success outcomes were not rendered. The BLS, BCC and PCG Details
  pages return HTTP 500 because the test database had no criteria for them, so they were not sampled. Bulk import,
  recalculate and session expiry were not run.
- No production environment, real user account, Entra sign-in, or real business data was used.
- No generated PDF or email output was found in the reviewed scope. CSV export remains application-owned.
- Independent accessibility testing remains with Defra/Atos. Microsoft Entra hosted pages require separate vendor
  evidence and follow-up by the application service owner.

## Evidence and rerun commands

- [Scan configuration](../../tests/Accessibility/wcag-scan.config.json)
- [Scan results](./wcag-scan-results.json)
- [Verdict file](./wcag-assessment.json)
- [HTML report](./wcag-2.2-report.html)
- [Summary JSON](./wcag-2.2-summary.json)

With the Development host and a safe test environment available, rerun from the repository root:

```powershell
node .github/skills/wcag-accessibility-assessment/scripts/scan-wcag.cjs `
  --config tests/Accessibility/wcag-scan.config.json `
  --out docs/accessibility/wcag-scan-results.json `
  --screenshots $env:TEMP/wcag-shots
node .github/skills/wcag-accessibility-assessment/scripts/build-wcag-report.cjs --root . `
  --scan docs/accessibility/wcag-scan-results.json `
  --summary-json docs/accessibility/wcag-2.2-summary.json
node .github/skills/wcag-accessibility-assessment/scripts/verify-report.cjs `
  --report docs/accessibility/wcag-2.2-report.html `
  --out $env:TEMP/wcag-report-verify
```
