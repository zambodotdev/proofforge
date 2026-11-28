# Prompt: ProofForge audit for a Lovable app

Paste this into your Lovable project's chat. Lovable's agent cannot run the scan for you, so the prompt has you run the free scan (about a minute) and paste the report in. Everything after that is work the Lovable agent can do inside the project.

```text
I ran a ProofForge security scan (proofforge.live, a read-only scan of this
app's public surface) on this project. The findings are pasted at the end of
this message. Work through them with me in this order:

1. First, summarize the findings back to me in severity order and tell me
   which ones you can fix inside this project and which ones need the
   Supabase dashboard or the hosting settings.
2. Critical fixes first. The rules:
   - If a Supabase service_role key (or any privileged API key) appears in
     the frontend code: it is burned. Tell me to revoke it in the provider
     console first. Then remove it from the client code, and move whatever
     it was doing into a Supabase Edge Function that reads the new key from
     the project's secrets. The browser must only ever use the anon key.
   - If a table is readable by anyone: enable row-level security on it in
     Supabase and add policies that scope reads and writes to the row's
     owner (auth.uid() = user_id is the usual shape). Public content that
     is meant to be public can keep a public read policy; say which tables
     those are and why.
   - If an .env file or similar is publicly reachable: tell me which
     credentials were in it so I can rotate all of them, and make sure the
     file is not part of the published output.
3. Then the CORS and header findings, at the level this platform allows.
   If a fix is not possible inside Lovable, say so plainly and tell me
   where it has to happen instead of pretending it is done.
4. Anything the report marks "inconclusive": explain what the scanner could
   not confirm from outside and what I should check manually. Do not guess.
5. When the fixes are in and I have republished, I will rescan and paste
   the new report. Then compare the two reports with me: closed, still
   open, or new.

Here is the report:
[PASTE YOUR PROOFFORGE REPORT HERE]
```

## Before you paste

1. Deploy your app and copy its public URL.
2. Run the free scan at https://proofforge.live and open your report.
3. Copy the findings (the report's copy options include the prompts written for Lovable; those work on their own too, one finding at a time. This prompt is for working the whole report in one session).

## Why the order matters

The service_role key comes first because it bypasses row-level security entirely: fixing RLS while the admin key is still in the bundle fixes nothing. Rotation comes before removal because the shipped bundle is already downloaded by whoever wanted it. The rescan comes last because a change in the project is not proof the published app changed.
