# The ProofForge badge: what it means and how to use it

A ProofForge badge is a small public status for an app that has been scanned: it links to a signed scan receipt and shows that specific, bounded checks ran at a specific time. It is evidence, not a certification. This page explains how an app earns one, how to display it, and the rules that keep it honest. The canonical policy lives at https://proofforge.live/badge and https://proofforge.live/receipts; this doc is the repo-side summary for builders.

## How an app earns a badge

1. Run an authorized scan of the app at [proofforge.live](https://proofforge.live) and fix what it finds.
2. Rescan after deploying the fixes. A code change alone is not proof the deployment changed.
3. Verify control of the domain from the private report, and choose to publish the receipt. Publishing is always the owner's choice; private reports stay private.
4. Eligible reports unlock the badge. Eligibility follows the receipt pass policy: grade B or better, score 75 or higher, no Critical, High, or inconclusive findings, and complete full-scan coverage.

The public receipt behind the badge contains the site, grade, score, severity counts, coverage states, a SHA-256 hash of the canonical findings, and an Ed25519 signature. It never contains finding evidence, private report links, email addresses, or paid fixes. Anyone can verify it without an account: `GET /api/verify/{report_id}` returns the payload, its canonical form, and the signature, checked against the public keys at `https://proofforge.live/.well-known/proofforge-signing-keys.json`.

## Displaying it

From your published report, use the badge snippet ProofForge gives you for your report; it points at your public verify page (`https://proofforge.live/verify/{report_id}`). In a README, the shape is:

```markdown
[![ProofForge scan](BADGE_IMAGE_URL_FROM_YOUR_REPORT)](https://proofforge.live/verify/YOUR-REPORT-ID)
```

Use the exact image URL and report ID from your own published report. Do not copy another app's badge, hotlink a badge you did not earn, or recreate the badge artwork yourself: the real badge is served by ProofForge so it can go stale honestly. It **greys out** when a newer check fails or the receipt ages past its freshness window, which is the point: a badge that cannot go stale is just a logo.

Prefer a text link? This is the honest form:

```markdown
[Public-surface scan by ProofForge](https://proofforge.live/verify/YOUR-REPORT-ID): grade and coverage at the link, checked on the date shown there.
```

## The honest-use rules

From the badge policy at proofforge.live/badge, restated:

- Use the badge only for the app and the report it represents. One app, one badge.
- Keep the report link intact. A badge that does not click through to its receipt is a claim, not evidence.
- The badge means: these public-surface checks ran, on this date, with this result. It does not mean the app is certified, penetration-tested, compliant, or guaranteed secure, and your page must not present it that way.
- Do not imply ProofForge reviewed your private repository or your signed-in workflows. It did not; it cannot.
- Refresh it: rescan and republish after material changes. Remove the badge if the underlying project changes materially or the displayed report no longer represents the current app.
- If the badge has greyed out, that is information, not a bug. Rescan, fix, republish.

## Checking someone else's badge

Click through to the verify page and read the receipt: the grade, the date, the coverage states. Or skip the page entirely: `GET https://proofforge.live/api/v1/grade?url=<the app URL>` returns a pass only when a current published receipt meets policy (under 30 days old, grade B or better, no Critical, High or inconclusive findings, complete coverage), and the ProofForge MCP tool `check_deployment_receipt` does the same check inside your coding agent. A missing, stale, or below-policy receipt returns a clear non-pass. The check reads the published proof only; it does not scan or contact the target app.
