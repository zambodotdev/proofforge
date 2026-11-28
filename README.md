# ProofForge

Free, read-only security scan for AI-built apps.

Paste a public app URL at [proofforge.live](https://proofforge.live). ProofForge checks the public surface of the app for the three failures AI-built apps ship most often:

- **Leaked keys and secrets** in client-side code (API keys, service keys, tokens shipped to the browser)
- **Open database exposure** on Supabase and Firebase (data readable by anyone because row-level security or database rules are off)
- **Missing security headers** on the app's responses

First fix free. No account. No repo access, no code upload: the scan reads only what any visitor's browser can already reach.

## Why this exists

AI builders ship fast, and the failure pattern is consistent: the app works, so it launches, and the security defaults nobody touched stay open. The canonical case is CVE-2025-48757: 170 of 1,645 Lovable-built apps examined in one study had exposed data, most of them because Supabase row-level security was never enabled. The keys and the data were reachable by anyone who looked. ProofForge is the look, done before an attacker does it.

## What it checks

- [What ProofForge checks](docs/what-proofforge-checks.md): every check class, what it looks for, and what it never does
- [How ProofForge is different](docs/how-proofforge-is-different.md): read-only by design, no code sent anywhere, and findings it cannot confirm are marked inconclusive instead of guessed at
- [Anatomy of an exposed app](docs/anatomy-of-an-exposed-app.md): the three finding patterns, what each one lets an attacker do, and the fix for each
- [The checks, as readable rules](rules/): the same checks written out as rule files anyone can read, reuse, or argue with

  - [Leaked secrets](rules/leaked-secrets.md)
  - [Supabase exposure](rules/supabase-exposure.md)
  - [Firebase exposure](rules/firebase-exposure.md)
  - [Security headers](rules/security-headers.md)

## For agents

[SKILL.md](SKILL.md) is an installable agent skill (`proofforge-audit`): an agent auditing an AI-built app can run the scan, read the findings, and apply the first fix.

Raw file, for agents that fetch skills by URL: https://raw.githubusercontent.com/zambodotdev/proofforge/main/SKILL.md

Run a scan: paste the app's public URL at https://proofforge.live (free, read-only, no account). The rule files above are the readable source for what each finding means and how the fix works.

## Who builds it

ProofForge is built by Brennan Zambo, creator of [Zambo](https://zambo.dev), the verifiable work layer for AI. Two separate products, one shared rule: evidence over trust. A scan result you cannot check is a claim; ProofForge shows its work.
