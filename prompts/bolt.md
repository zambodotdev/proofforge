# Prompt: ProofForge audit for a Bolt app

Paste this into your Bolt project's chat after running the free scan. Bolt's agent works inside the project; the scan runs outside it, which is exactly why the pair works: the scan sees what a stranger sees.

```text
I ran a ProofForge security scan (proofforge.live, a read-only scan of this
app's published site) on this project. The findings are pasted at the end of
this message. Work through them with me in this order:

1. Summarize the findings in severity order, and for each one tell me
   whether the fix belongs in this project's code, in environment variable
   settings, or in the backend dashboard (Supabase, Firebase).
2. Critical fixes first. The rules:
   - Any privileged key in the frontend code (a Supabase service_role key,
     a Stripe secret key, an OpenAI or Anthropic key, anything similar) is
     burned. I will revoke and reissue it in the provider console. Your job:
     remove it from the client code, store the new key as a server-side
     environment variable only, and move the calls that need it behind a
     server route or function. Never prefix a secret with VITE_: Bolt ships
     VITE_ variables to the browser.
   - A Supabase table readable by anyone: enable row-level security and add
     owner-scoped policies (auth.uid() = user_id for reads is the usual
     shape). Tell me the exact SQL or dashboard steps if you cannot apply
     it from here.
   - Firebase rules that allow public read or write: replace them with
     authenticated, owner-scoped rules.
   - A public .env file or source map: remove it from the published output
     and list every credential it contained so I can rotate them.
3. Then CORS and the missing security headers, in the project's server or
   hosting configuration where possible. If this stack cannot set a header,
   say so and tell me where it has to be set.
4. Anything marked "inconclusive": tell me what could not be confirmed from
   outside and how I can check it manually. Do not guess either way.
5. When I have redeployed, I will rescan and paste the new report. Compare
   the two with me: what closed, what is still open, what is new.

Here is the report:
[PASTE YOUR PROOFFORGE REPORT HERE]
```

## Before you paste

1. Publish or deploy your Bolt app and copy the public URL.
2. Run the free scan at https://proofforge.live.
3. Paste the findings into the prompt above. The report also contains per-finding prompts written for Bolt; use this prompt when you want the whole report worked in one session, in severity order, ending with a rescan comparison.
