# Rule: leaked secrets in client code

**Fetches:** the app's HTML and the JavaScript bundles it loads, exactly as a browser would.

**Finding:** credential material in shipped code whose privilege is the problem:

- A Supabase `service_role` key (bypasses row-level security; full database access)
- Cloud provider keys with write or admin scope
- Private keys, signing secrets, webhook secrets
- Payment, email, or AI provider keys not restricted to a public, client-safe role

**Not a finding:**

- A Supabase anonymous key or Firebase web config: public by design, safe when the data layer is guarded
- Publishable keys explicitly designed for client use, with their restrictions intact

**Why it matters:** anything in a client bundle is public the moment the app deploys. A privileged key there is not a risk, it is a disclosure. The fix always starts with rotation: the exposed key is burned even after it is removed from the code.
