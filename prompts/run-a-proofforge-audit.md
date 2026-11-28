# Prompt: run a ProofForge audit and fix what it finds

For Claude Code, Codex, Windsurf, or any coding agent that can make HTTP requests or use MCP tools. Paste the block below into your agent, replacing the URL with your deployed app's public URL.

```text
Run a ProofForge security audit on my deployed app and fix what it finds.

App URL: https://YOUR-APP-URL
I confirm I own this app and authorize the scan.

ProofForge is a free, read-only, public-surface scanner at https://proofforge.live.
Use the first route available to you:

1. MCP: if you can add an MCP server, connect to https://proofforge.live/mcp
   (Streamable HTTP, no API key) and use its tools: scan_url, get_report,
   explain_finding, check_deployment_receipt.
2. REST: POST https://proofforge.live/api/v1/scan with JSON
   {"url": "https://YOUR-APP-URL", "owner_confirmed": true}. The response
   contains a private scan_id. Poll GET /api/v1/scan/{scan_id} with header
   "Authorization: Bearer {scan_id}" until status is "done", and follow
   get_report pagination until you have read every finding.
3. If you cannot reach the internet: stop and ask me to run the free scan at
   https://proofforge.live myself and paste the report to you. Then continue
   from step 2 below with the pasted report.

Then:

1. Summarize the report for me first: grade, score, and the findings in
   severity order, before changing anything.
2. Treat any finding marked "inconclusive" honestly: tell me what could not
   be confirmed from outside and what would settle it. Never present it as a
   vulnerability, and never silently drop it. A blocked check is not a pass.
3. Fix the findings in severity order, Critical first. Rules for fixing:
   - A leaked privileged key is burned. Revoke and rotate it in the provider
     console FIRST, then move it server-side. Never call or test a leaked key.
     Never put a secret in a client-side variable (no VITE_, NEXT_PUBLIC_,
     or PUBLIC_ prefixes for secrets).
   - Open Supabase tables: enable row-level security and add owner-scoped
     policies. Open Firebase: replace public rules with authenticated,
     owner-scoped rules.
   - Exposed .env or .git files: remove them from the deployment output and
     rotate every credential they contained.
   - Headers and CORS: fix at the platform or framework config level.
   Show me each change before applying it when the change touches auth,
   database rules, or keys.
4. After the fixes are deployed, run the scan again on the same URL and
   compare: list which findings closed, which remain, and which are new.
   Do not tell me the app is "secure": a clean ProofForge result means no
   leaks were found in what the app ships publicly, and that is how you
   should phrase it.
5. Keep the scan_id and report URL private: never write them into commits,
   public issues, or logs.

If the scan reports that a database with real user data was readable under
public rules, tell me plainly that the data should be treated as disclosed.
```

## What this prompt makes the agent do differently

- It forces an authorization confirmation before any scan runs, which ProofForge requires anyway.
- It forbids the two classic agent mistakes: testing a leaked key to "check if it works", and deleting a key from the bundle without rotating it.
- It ends with a rescan and a comparison, so "fixed" is verified against the live deployment instead of assumed from the code change.
- It keeps the honesty rules from the report intact: inconclusive stays inconclusive, and a clean public scan is never inflated into "the app is secure".

The permanent version of this procedure is the [proofforge-audit skill](../SKILL.md).
