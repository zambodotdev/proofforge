# Prompt: ProofForge audit for a Replit app

Paste this into Replit's agent or assistant chat after running the free scan on your deployed Replit app (your `.replit.app` domain or your custom domain).

```text
I ran a ProofForge security scan (proofforge.live, a read-only scan of this
app's deployed site) on this project. The findings are pasted at the end of
this message. Work through them with me in this order:

1. Summarize the findings in severity order. For each one, say whether the
   fix is in this repl's code, in the Secrets pane, or in an external
   dashboard (Supabase, Firebase, the key provider).
2. Critical fixes first. The rules:
   - Any privileged key that appears in frontend code (a Supabase
     service_role key, a payment or AI provider secret) is burned. I will
     revoke and reissue it in the provider console. Your job: delete it
     from the client code, put the new key in the Secrets pane, and move
     the calls that need it into server-side code that reads the secret
     from the environment. The browser must never receive it.
   - A Supabase table readable by anyone: enable row-level security and add
     owner-scoped policies. Give me the exact SQL if you cannot apply it
     from here.
   - Firebase rules open to the public: replace them with authenticated,
     owner-scoped rules.
   - A public .env file or source map in the deployment: remove it from
     what gets served, and list every credential it exposed so I can
     rotate them all.
3. Then CORS and missing security headers, in the server framework's
   configuration (middleware or response headers in code), and confirm the
   deployment actually serves them.
4. Anything marked "inconclusive": explain what the scanner could not
   confirm from outside and how I can verify it manually. Do not guess.
5. After I redeploy, I will rescan the same URL and paste the new report.
   Compare the two with me: closed, still open, or new. Do not call the
   app "secure": a clean scan means no leaks found in what the app ships
   publicly.

Here is the report:
[PASTE YOUR PROOFFORGE REPORT HERE]
```

## Before you paste

1. Deploy the app (Deployments in Replit) and copy the public URL. A workspace preview URL is not the public surface; scan the deployed one.
2. Run the free scan at https://proofforge.live.
3. Paste the findings into the prompt above. Replit-specific reminder the prompt already encodes: secrets belong in the Secrets pane and in server code only. If a secret ever lived in a file the deployment serves, rotating it is step one, not an afterthought.
