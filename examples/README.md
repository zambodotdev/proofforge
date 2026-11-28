# Examples

## [sample-report-walkthrough.md](sample-report-walkthrough.md)

An annotated reading of the public [sample report](https://proofforge.live/sample-report): every finding explained, why it is ranked where it is, and the order to fix in. The sample is a real scanner run against isolated, fake-data responses for a fictional demo app (Grade F, 13 findings, 3 critical). Start here if you want to know what a ProofForge report actually tells you before you scan your own app.

## [github-actions-scan.yml](github-actions-scan.yml)

An example GitHub Actions workflow, published as documentation. It is **not** a Marketplace action and installing it publishes nothing. Copy it into your own repository's `.github/workflows/` folder and it will:

1. Start a free ProofForge scan of your deployed URL through the public API (`POST /api/v1/scan`, with the owner confirmation the API requires).
2. Poll for the bounded summary.
3. Fail the job if the scan finds anything Critical, so a leaked key or an open database table cannot ship silently.

It also includes an alternative `receipt-gate` job: if you publish a ProofForge scan receipt for your app (owner-verified, signed, public), the job checks that the proof exists and is current via `GET /api/v1/grade`, without scanning anything. A pass requires a receipt under 30 days old, grade B or better, no Critical, High or inconclusive findings, and complete coverage.

Notes that matter:

- Only scan apps you own or are authorized to test. The `owner_confirmed` flag in the workflow is that confirmation.
- The `scan_id` the API returns is a private bearer capability. The example masks it and never prints the private report link. Keep it that way in your copy.
- Scans are rate-limited (up to 6 per hour, 30 per day per IP) and read-only, at most 40 requests against your app.
- API reference: https://proofforge.live/docs/api and https://proofforge.live/openapi.json
