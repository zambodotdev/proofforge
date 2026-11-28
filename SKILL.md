---
name: proofforge-audit
description: Scan an AI-built app's public surface for leaked keys, open Supabase/Firebase data, and missing security headers, then apply the first fix. Use when auditing an app built with Lovable, Bolt, Replit, v0, Cursor, or similar AI builders, or when a user asks whether their shipped app leaks data.
---

# ProofForge Audit

ProofForge (https://proofforge.live) runs a free, read-only scan of an app's public URL. It checks only what an unauthenticated visitor can already reach. It never needs repo access, credentials, or an account.

## When to use

- A user has shipped an app built with an AI builder and wants to know if it leaks
- Before a launch, a demo, or handing an app to a client
- After any change to database rules, row-level security, or environment variables
- When an app handles user data through Supabase or Firebase

## Procedure

1. Get the app's public URL from the user. If the app is not deployed yet, stop: the scan needs the live public surface.
2. Run the scan at https://proofforge.live with that URL.
3. Read the findings in severity order. Each finding names the exposure, the evidence the scan found on the public surface, and the fix.
4. Treat any finding marked **inconclusive** honestly: the scan could not confirm it from outside. Tell the user what could not be confirmed and what would settle it, rather than reporting it as a vulnerability or dropping it.
5. Apply the first fix (free) with the user, then re-scan to confirm the exposure is closed.

## The checks

- **Leaked keys in client code**: privileged credentials (for example a Supabase `service_role` key) present in shipped JavaScript. Public anonymous keys are expected and are not leaks; the test is the key's privilege.
- **Open Supabase data**: tables readable with the project's public anonymous key because row-level security is disabled or policies are wide open (the CVE-2025-48757 pattern).
- **Open Firebase data**: Realtime Database or Firestore rules allowing anonymous read.
- **Missing security headers**: content security policy, frame protection, strict transport security, content-type options, referrer policy.

## Rules of conduct

- Never ask the user for production credentials to "help check." The scan is public-surface only by design.
- A leaked key is burned the moment it is found in public code: the fix always starts with rotation, not just removal.
- If a database held real user data under public rules, say plainly that the data should be treated as disclosed; the scan cannot prove a negative about who read it.
