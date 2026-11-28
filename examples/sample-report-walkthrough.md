# Walkthrough: reading a ProofForge sample report

The live sample report is at https://proofforge.live/sample-report. It is a fully unlocked report the real ProofForge scanner produced against isolated, fake-data responses for a fictional app at demo.proofforge.live. No live site or real database was scanned. The findings below are the scanner's real output shape against that fixture, annotated: what each finding means, why it is ranked where it is, and the order to fix in.

**Result: Grade F. 13 problems found: 3 Critical, 2 High, 2 Medium, 6 Low, 1 Inconclusive.**

Scoring, for reference: start at 100, Critical −35, High −15, Medium −6, Low −2, and any Critical caps the score at 39. One critical is enough to fail the grade. This app has three.

## The criticals (fix these before anything else)

### 1. Supabase `service_role` key exposed (Critical)

Evidence in the report: `bundle.js` contains a token whose decoded role is `service_role`, shown masked (first and last characters only).

What it means: the `service_role` key is Supabase's admin key. It bypasses row-level security entirely. It is sitting in a JavaScript file every visitor downloads, so every visitor has it. Whoever holds it can read, change, and delete every table through the project's public API, no login involved.

Fix order matters: **rotate first**. Revoke the key in the Supabase dashboard and issue a new one, because removing it from the bundle does nothing about the copies already downloaded. Then move every privileged operation behind a server route or edge function that holds the new key in a server-only environment variable, let the browser use the anonymous key with RLS doing the guarding, rebuild, and purge cached bundles. The report's fix prompt says it the way you paste it into your builder: never use `VITE_` or `NEXT_PUBLIC_` prefixes for a secret, because those are shipped to the browser by design.

Rule: [leaked-secrets.md](../rules/leaked-secrets.md)

### 2. Table `profiles` is readable by anyone, about 42 rows (Critical)

What it means: the scan probed the table with the project's public anonymous key and could count its records. The probe is count-only: it reads the total from the response headers and never requests row values. The report is careful about what this proves: a readable count shows the table answers anonymous requests; it does not by itself prove a breach happened, and the scan cannot see whether the rows hold personal data. Treat it as an open door, because that is what it is: the same request with row selection is the one an attacker makes.

Why it happens: row-level security is off on the table, or a policy grants public read. The developer never sees it in testing because every key they try reads the data, including the one everyone else has. This is the CVE-2025-48757 pattern (170 of 1,645 Lovable apps in one study).

Fix: enable RLS on the table and add owner-scoped policies (for example `auth.uid() = user_id` for reads). The app keeps working for signed-in users; the anonymous request returns nothing. Then re-test as a stranger.

Rule: [supabase-exposure.md](../rules/supabase-exposure.md)

### 3. Environment file publicly accessible (Critical)

What it means: a configuration file (an `.env`-class file) answers a public request with a real file signature. The scan flags these only on signature and content type, and never displays the contents. Environment files hold exactly the credentials the rest of this report is about, so a public one can hand out every key at once.

Fix: block the path at the host, remove the file from the deployment output, rotate every credential that was in it, and redeploy.

## The highs

### 4 and 5. Untrusted CORS origin combined with credentials (High, two endpoints)

What it means: the app reflects arbitrary origins back in `Access-Control-Allow-Origin` while also allowing credentials. A page on any other site can then make credentialed requests to this app from a visitor's browser and read the responses. Wildcard-with-credentials is also simply invalid in browsers and should be corrected wherever it appears.

Fix: allow only your own origins, and never combine a reflected origin with credentials.

## The mediums

### 6. Production source map publicly accessible (Medium)

A public `.map` file reconstructs your original source code, comments included, from the shipped bundle. Sometimes that is a deliberate choice for debugging. If it is not deliberate, turn source maps off for production builds or put them behind authentication.

### 7. No framing protection header (Medium)

Without `X-Frame-Options` or a CSP `frame-ancestors` directive, other sites can embed this app in a frame, which is the setup for clickjacking. The report lists this again in the low-severity header detail (finding 10); the medium entry is the headline, the low entry is the specific header.

## The lows (all headers, all cheap)

8. **No HTTPS-only browser policy** (no `Strict-Transport-Security`): browsers are not told to stay on HTTPS after the first visit.
9. **No enforced Content-Security-Policy**: no site-defined limits on script sources or framing. A tailored CSP reduces the impact of injected scripts; it does not repair an injection flaw by itself.
10. **No `X-Frame-Options`**: the specific header behind finding 7.
11. **No MIME-type protection** (no `X-Content-Type-Options: nosniff`): browsers may reinterpret a response as a different file type than intended.
12. **No explicit referrer policy**: the browser default decides how much of your URLs leak to third parties on outbound clicks.
13. **No explicit browser-feature policy** (no `Permissions-Policy`): camera, microphone, and location are not explicitly restricted.

None of these exposes a database. Together they say the deployment defaults were never reviewed, which is exactly the environment where findings 1 to 3 happen. Most hosts add the whole set with a few lines of configuration.

Rule: [security-headers.md](../rules/security-headers.md)

## The parts of the report that are not findings

- **Info: Supabase anon key is public by design.** Listed on purpose. An anonymous key in client code is normal; RLS is what guards the data. A scanner that flags the anon key itself teaches builders to ignore scanners.
- **Info: admin route responds publicly at `/admin`.** A response does not prove the route is unprotected; authorization may be enforced server-side. The scan never attempts a login. It is a note to confirm, not a verdict.
- **Inconclusive: Firebase not fully tested.** No Firebase configuration was identified in the app, so the Firebase checks could not run. The report records this in the coverage table as inconclusive rather than passing it. A blocked or inapplicable check never becomes a green checkmark.
- **Passes are listed too.** The report shows what was checked and came back clean: the other `.env` variants and `.git` paths returned no file signature, HTTP redirects permanently to HTTPS, and `/dashboard` and `/api/admin` showed no obvious public admin response. A report that only lists failures hides its own coverage.
- **Count-only exposure estimate.** The report estimates about 42 records across 1 data set could be counted through the public interface, and states that no record values were requested or retained, and that sensitive-looking field names come from schema metadata only. That restraint is the product working as designed.

## The fix order the report gives

1. Rotate and relocate the `service_role` key (finding 1).
2. Enable RLS and owner-scope the policies on `profiles` (finding 2).
3. Close and rotate the environment file (finding 3).
4. Restrict CORS to your own origins (findings 4 and 5).
5. Decide on the source map, add the header set (findings 6 to 13).
6. Rescan and compare: the report links each check back to its open rule, and a rescan from the same report shows which findings actually closed.

Every fix in the real report is written as a prompt tailored to the builder that made the app (the sample offers Lovable, Bolt, Replit, Cursor, v0, Claude Code, Windsurf, Base44, Firebase Studio, Codex, Copilot, or Generic). The [prompts/](../prompts/) folder in this repo contains the reverse: prompts your users paste into their builder to run this audit and apply the fixes in order.

Run the same scan on a real app you own: https://proofforge.live
