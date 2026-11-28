# ProofForge checks, as rules

The hosted scan at [proofforge.live](https://proofforge.live) runs these checks against an app's public surface. They are written out here in the open, in the spirit of community rule sets like nuclei-templates: anyone can read exactly what is tested, reuse the definitions, or argue with them. A scanner whose checks are secret asks for trust; these ask for review.

Each rule states what it fetches, what counts as a finding, and what does not.

- [leaked-secrets.md](leaked-secrets.md): privileged keys and secrets in client-side code
- [supabase-exposure.md](supabase-exposure.md): tables readable through the public anonymous key
- [firebase-exposure.md](firebase-exposure.md): databases with public read rules
- [security-headers.md](security-headers.md): missing baseline response headers

Two rules govern every check:

1. **Public surface only.** A check may only use requests an unauthenticated visitor could make. No logins, no credentials, no writes.
2. **Inconclusive is a result.** If a check cannot confirm exposure from the public surface, the result is inconclusive with the reason, never a guessed finding and never silent omission.
