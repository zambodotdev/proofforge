# Rule: open Supabase exposure

**Fetches:** using the project's public anonymous key (found in the app's own client code, where it legitimately lives), a read request against representative tables through the project's public REST endpoint.

**Finding:** a table returns rows to the anonymous key that an unauthenticated visitor should not see: user records, orders, messages, or any application data beyond deliberately public content. The usual causes:

- Row-level security disabled on the table
- A policy granting public or `anon` read without an owner scope

**Not a finding:** tables intentionally published (a public blog's posts, a product catalog) returning their public content.

**Why it matters:** this is the CVE-2025-48757 pattern. In the studied set, 170 of 1,645 Lovable apps had data exposed this way. The anonymous key is not the vulnerability; the missing RLS is. The developer's testing never shows it, because every key they try reads the data, including the one everyone else has.

**Fix shape:** enable row-level security, add owner-scoped policies (for example `auth.uid() = user_id` for reads), re-test anonymously.
