# Prompt: ProofForge audit in Cursor

For Cursor's agent mode, in a project whose app is deployed. Cursor's agent can make HTTP requests through its tools; if yours cannot, the prompt falls back to you pasting the report.

```text
Run a ProofForge security audit on this project's deployed app and fix what
it finds, with me reviewing changes to auth, database rules, and keys.

Deployed URL: https://YOUR-APP-URL
I own this app and authorize the scan.

1. Start the scan. Preferred: add the ProofForge MCP server to this
   workspace (https://proofforge.live/mcp, Streamable HTTP, no API key) and
   use scan_url with owner_confirmed: true. Otherwise POST
   https://proofforge.live/api/v1/scan with
   {"url": "https://YOUR-APP-URL", "owner_confirmed": true} and poll
   GET /api/v1/scan/{scan_id} with "Authorization: Bearer {scan_id}" until
   done. If you have no network access, ask me to run the free scan at
   https://proofforge.live and paste the report instead.
2. Before editing anything, summarize: grade, score, findings in severity
   order, and which files or settings each fix touches.
3. Fix in severity order. Non-negotiables:
   - A privileged key in shipped client code is burned: I rotate it in the
     provider console first; you remove it from the bundle, put the new key
     in a server-only environment variable, and move privileged calls
     behind a server route. Never add a secret to a VITE_, NEXT_PUBLIC_, or
     PUBLIC_ variable, and never test a leaked key by calling it.
   - Open Supabase tables: enable RLS, owner-scoped policies. Open Firebase
     rules: authenticated, owner-scoped rules.
   - Public .env, .git, or source maps: exclude them from the build output
     and deployment, and list every credential they exposed for rotation.
   - Headers and CORS: set them in the framework or host config in this
     repo (next.config, vercel.json, _headers, server middleware, as
     appropriate), not in page code.
4. "Inconclusive" findings: report what could not be confirmed from outside
   and what manual check would settle it. Do not resolve them by guessing.
5. After I deploy the fixes, rescan the same URL and diff the results:
   closed, still open, new. Phrase a clean result as "no leaks found in
   what the app ships publicly", never "the app is secure".
6. Never commit the scan_id, the private report URL, or any credential
   into this repository.
```

## Setup tip

Adding the MCP server once (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "proofforge": { "url": "https://proofforge.live/mcp" }
  }
}
```

With the server connected, the same prompt also unlocks `check_deployment_receipt`: after a rescan, the app owner can publish a signed receipt, and future sessions can verify the deployment's proof in one call instead of rescanning. Details: https://proofforge.live/receipts
