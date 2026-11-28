# FAQ: ProofForge and AI-built app security

Short answers with the substance behind them. Every answer links to the free tool or doc that lets you check for yourself.

## Is my Lovable app leaking?

The three ways a Lovable app usually leaks: a privileged key (above all a Supabase `service_role` key) in the shipped JavaScript, a Supabase table readable because row-level security is off, and public files like `.env`. Lovable's built-in scan reads your project; it does not test what a stranger can pull from the published site. Paste your published URL into the [free scan](https://proofforge.live) and you will know in about a minute, or work the [pre-launch checklist](pre-launch-checklist.md) by hand. Background: [the Lovable outside check](https://proofforge.live/check/lovable).

## How do I check whether my Supabase RLS is actually on?

Use your project's own public anonymous key and ask for a table as a stranger:

```bash
curl -i "https://YOUR-PROJECT.supabase.co/rest/v1/YOUR_TABLE?select=*&limit=1" \
  -H "apikey: YOUR-ANON-KEY" -H "Authorization: Bearer YOUR-ANON-KEY"
```

Rows back means anyone can read the table. An empty result or a permission error means RLS is doing its job for that table. Test every table that holds real data, and also test cross-user reads (can user B read user A's rows), which is what the free [two-account test](https://proofforge.live/two-account-test) automates locally. Guided version with four tests: [Supabase RLS checker](https://proofforge.live/tools/supabase-rls-checker). Rule: [supabase-exposure.md](../rules/supabase-exposure.md).

## Is the Supabase anon key in my code a leak?

No. The anonymous key is public by design; it identifies your project, it does not unlock it. What protects your data is row-level security. The dangerous key is `service_role`, which bypasses RLS entirely and belongs only on a server. If you are not sure which key you found, decode it: the JWT's `role` claim says `anon` or `service_role`. Free decoder that runs locally in your browser: [Supabase JWT role decoder](https://proofforge.live/tools/supabase-jwt-role-decoder).

## Did my AI-built app expose my API keys?

Check what your deployed app ships, not what your project looks like. Download the production JavaScript bundle and search it for provider patterns: `sk_live`, `sk-proj`, `sk-ant`, `AKIA`, `xoxb`, `service_role`, `-----BEGIN`. Builders routinely place keys where the code needs them, and browser code ships to everyone. The free [exposed API key checker](https://proofforge.live/tools/exposed-api-key-checker) does this against your live site and tells you what to rotate first. If a privileged key is there, treat it as disclosed: rotate it in the provider console, then move the call server-side. Deleting it from the code without rotating changes nothing.

## My Firebase rules are open. What do I do?

Replace the starter rules (`"rules": { ".read": true, ".write": true }` or the Firestore equivalent) with authenticated, owner-scoped rules, and test three ways before you redeploy: signed out, as the owner, and as an unrelated user. If the database held real user data under public rules, treat that data as disclosed; you cannot prove it was not read. Walkthrough: [open Firebase rules fix](https://proofforge.live/fix/firebase-open-rules) and the [Firebase rules checker](https://proofforge.live/tools/firebase-rules-checker). Rule: [firebase-exposure.md](../rules/firebase-exposure.md).

## How is ProofForge different from my builder's built-in security scan?

Built-in scans read your project: the code, the configuration, the rules as written. ProofForge reads your **deployed app** from outside, the way a visitor or an attacker sees it: the bundle that actually shipped, the tables that actually answer, the headers actually served. The two disagree often, because deployments drift from projects: a stale bundle, a public file the host serves, a policy that was never applied. They are complements. Use the built-in scan while you build; use the outside check before you call it shipped. More: [how ProofForge is different](how-proofforge-is-different.md).

## Is it safe to run ProofForge on my production app?

Yes, within its published limits. The scan is passive and read-only: at most 40 HTTP requests, no logins, no writes, no password guessing, no fuzzing, and it never uses a secret it finds. Supabase probes request record counts only, never row values. It identifies itself as `ProofForgeBot/1.0`, refuses private and internal addresses, and site owners can opt out. Full detail: [methodology](https://proofforge.live/methodology) and [bot policy](https://proofforge.live/bot). Only scan apps you own or have permission to test; the scan asks for that confirmation and so should you.

## What does "inconclusive" mean in a report?

The check could not be confirmed from the public surface, and ProofForge says so instead of guessing. Example: an app with no Firebase configuration identified gets an inconclusive Firebase result, not a pass. Inconclusive findings appear in the report's coverage table with the reason. A blocked check never becomes a passing result, and a published receipt cannot pass policy while any finding is inconclusive.

## Does a clean scan mean my app is secure?

No. It means no leaks were found in what your app ships publicly: the bundles, files, headers, and anonymous backend signals a stranger can reach. It cannot see your server code, your auth logic, or anything behind a login, and it is not a penetration test or a compliance audit. It is the check that catches the open door, which for AI-built apps is the failure that actually happens. See [what ProofForge checks](what-proofforge-checks.md) for the exact boundary.

## What does it cost?

The scan, the grade, every finding's severity, and the first fix are free, with no account. Unlocking every fix and builder prompt is $9 one-time. Fix + Guard ($29 one-time) adds builder-specific rules and on-demand rescans. The buyer due-diligence report is $79 one-time. Agents can also buy a single full scan over x402 for $0.25 with no account. Published pricing: [proofforge.live/pricing](https://proofforge.live/pricing).

## Can my coding agent run ProofForge itself?

Yes. Three routes: the free MCP server (`https://proofforge.live/mcp`, no API key, tools `scan_url`, `get_report`, `explain_finding`, `check_deployment_receipt`), the REST API (`POST /api/v1/scan`, contract at [openapi.json](https://proofforge.live/openapi.json)), or the installable [proofforge-audit skill](../SKILL.md) from this repo. Copy-paste prompts that drive the whole audit and fix loop: [prompts/](../prompts/).

## What is the badge on some apps?

A domain-verified status badge an owner can publish after an eligible scan. It links to a signed public receipt (grade, score, counts, coverage, report hash, Ed25519 signature) and greys out if checks fail or the proof goes stale. It is evidence that specific checks ran at a specific time, not a certification. Full explanation: [the badge](badge.md) and [receipts](https://proofforge.live/receipts).

## I am buying an app on Flippa or Acquire.com. Can I check it first?

Only with the seller's permission, or by asking the seller to run the free scan and share the report. The $79 buyer report is built for this: an outside-in check of the live app (keys, open data signals, headers, public files) in one signed document, with 12 questions to ask the seller. Deeper database and file probes wait for owner authorization. Free starting point: [the pre-bid checklist](https://proofforge.live/checklist/before-you-buy-an-ai-built-app).
