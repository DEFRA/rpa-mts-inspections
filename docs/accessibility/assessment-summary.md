# Accessibility assessment summary

## Result and scope

The application **does not conform to WCAG 2.2 Level AA** on the evidence assessed. The application-owned web area
met 16 of 55 criteria (29%): 4 pass, 6 fail, 12 not applicable, and 33 not tested. The 29% is a progress measure for
this sample, not a conformance claim. Six failed criteria prevent a conformance claim, and the untested criteria
leave the wider application unassessed.

Four local anonymous states were browser-scanned: access denied, authentication failed, signed out, and application
error. Protected and role-specific pages, data-dependent states, and form outcomes were not browser-tested. The
Microsoft Entra hosted identity area is outside the application team's control; all 55 criteria there are not tested.
The application service owner should review a current Entra-specific accessibility conformance report with Microsoft.

## Failed criteria and recorded fixes

| Issue | Criteria | Finding and recommended disposition |
|---|---|---|
| A11Y-01 | 2.4.4, 4.1.2 | The shared Home icon link has no accessible name. Add `aria-label="Home"` or visually hidden “Home” text while keeping the decorative icon hidden from assistive technology. |
| A11Y-02 | 1.4.4 | `maximum-scale=1` prevents browser zoom. Remove it from the viewport declaration and verify text at 200% zoom. |
| A11Y-03 | 1.4.11 | The brand-link focus outline measured 1.2:1 against `#222222`, below 3:1. The assessment proposes a 3px `#ffbf47` outline (9.69:1 against that background); verify all focusable controls and obtain design approval for the visual change. |
| A11Y-04 | 2.4.2 | The shared layout gives distinct pages the same generic title. Render a descriptive page-specific title, including for error and access-denied states; the service owner should approve the wording convention. |
| A11Y-05 | 2.2.1 | The 30-minute sliding session has no in-app warning or extension control. Agree an accessible warning and extension/preservation behavior with security and product owners, then test actual expiry behavior. |

These are assessor recommendations, not completed fixes. Detailed evidence, affected states, impact, and issue notes are
in [the WCAG assessment](./wcag-assessment.json) and [the full HTML report](./wcag-2.2-report.html).

## Limitations and other areas

- No screen-reader, voice-control, or speech-input testing was performed. NVDA and Windows Narrator were recorded as
  not performed.
- Microsoft Edge was the only browser used. Four states were scanned; protected, role-specific, database-backed, and
  validation/success states were not tested.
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
