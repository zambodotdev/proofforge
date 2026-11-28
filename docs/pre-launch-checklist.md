# Pre-launch security checklist for AI-built apps

Fifteen minutes of checks before you ship an app built with Lovable, Bolt, Replit, Cursor, v0, or any other AI builder. Every check here can be done by hand, free, with nothing but a browser and a terminal. Each one says what to look at, what good looks like, and the fix if it is wrong.

The hosted [ProofForge scan](https://proofforge.live) runs all of this (and more) against your public URL in one pass, free, with the first fix included. This checklist is the manual version, and it stands alone.

## 1. Search your shipped JavaScript for secrets

Your app's JavaScript bundle is public. Anything in it is public.

1. Open your deployed app, view source, and find the main `.js` bundle URL.
2. Download it and search for: `service_role`, `sk_live`, `sk-`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `AWS_SECRET`, `-----BEGIN`, `xoxb-`, `SG.`, `ghp_`.
3. Good: none of these appear. Keys named `VITE_...`, `NEXT_PUBLIC_...`, or `PUBLIC_...` are shipped to the browser by design, so anything stored under those names must be safe to publish.
4. Fix: if a privileged key is in the bundle, it is burned. Rotate it in the provider's console first, then move the call behind a server route or edge function that holds the new key, and redeploy.

The one exception that is not a leak: a Supabase **anonymous** key or a Firebase web config in client code is public by design. What matters is what those keys can reach, which is the next three checks.

## 2. Test your Supabase tables as a stranger

Row-level security (RLS) is the lock. The anonymous key is just the doorbell.

1. Find your project URL and anon key in your app's client config (they are public, that is normal).
2. Run this against each table that holds real data, replacing the values:

```bash
curl -i "https://YOUR-PROJECT.supabase.co/rest/v1/YOUR_TABLE?select=*&limit=1" \
  -H "apikey: YOUR-ANON-KEY" \
  -H "Authorization: Bearer YOUR-ANON-KEY"
```

3. Good: `[]` or a permission error for tables a stranger should not read.
4. Bad: rows come back. Anyone on the internet can read the whole table the same way.
5. Fix: in the Supabase dashboard, enable RLS on the table and add owner-scoped policies, for example `auth.uid() = user_id` for reads. Then re-run the curl as a stranger and as a signed-in test user. This is the CVE-2025-48757 pattern: 170 of 1,645 Lovable apps in one study were exposed exactly this way.

More tests, including cross-user reads: [the free Supabase RLS checker](https://proofforge.live/tools/supabase-rls-checker) and the [two-account test](https://proofforge.live/two-account-test).

## 3. Check your Supabase storage buckets

1. In the dashboard, list your buckets. Any bucket set to **public** serves its files to anyone with the URL.
2. Good: public buckets hold only files you intend to publish (avatars, product images). Nothing with a private-sounding name (invoices, documents, uploads) is public.
3. Fix: make the bucket private and serve files through signed URLs.

## 4. Read your Firebase rules as a stranger

1. Realtime Database: try reading your database URL with `/.json` appended, signed out. Firestore: check the rules in the Firebase console.
2. Bad: rules that say `"rules": { ".read": true, ".write": true }`, or a Firestore rule granting read to anyone. Those are the starter rules every tutorial begins with. They are not launch rules.
3. Fix: authenticated, owner-scoped rules. Keep genuinely public content in its own collection with read-only public rules if you need it. If real user data already sat under public rules, treat it as disclosed: you cannot prove nobody read it.

Guided version: [the free Firebase rules checker](https://proofforge.live/tools/firebase-rules-checker).

## 5. Probe the files that should not exist in public

Each of these should return a 404 (or your app's normal not-found page), never real content:

```bash
for p in /.env /.env.local /.env.production /.git/HEAD /.git/config; do
  echo "$p -> $(curl -s -o /dev/null -w '%{http_code}' https://YOUR-APP$p)"
done
```

- Good: 404s, or your framework's HTML error page.
- Bad: a 200 with environment variables or git configuration. Rotate every credential in the file, remove it from the deployment, and redeploy.
- Watch out: some hosts return 200 with an HTML fallback page for every path. That is not a leak. ProofForge flags these files only on a real file signature and a non-HTML content type, and never displays the contents.

Guided version: [the free .env, .git and source map checker](https://proofforge.live/tools/env-file-checker).

## 6. Check for public source maps

1. In your main bundle, look for `sourceMappingURL` at the end of the file.
2. If it names a `.map` file, try opening that URL. A public source map hands anyone your original, commented source code.
3. Fix: disable source maps in production builds, or restrict them at the host. Some teams keep maps for their own debugging behind authentication. Public is the problem.

Guided version: [the free source map checker](https://proofforge.live/tools/source-map-checker).

## 7. Read your response headers

```bash
curl -sI https://YOUR-APP | grep -iE 'strict-transport|content-security|x-frame|x-content-type|referrer-policy|permissions-policy'
```

The baseline set, and what each one does:

- `Strict-Transport-Security`: keeps browsers on HTTPS after the first visit.
- `Content-Security-Policy` (or at least `frame-ancestors`): limits where scripts load from and who may frame your app.
- `X-Frame-Options`: stops other sites embedding your app (clickjacking).
- `X-Content-Type-Options: nosniff`: stops browsers reinterpreting files as another type.
- `Referrer-Policy`: controls how much of your URLs leak to third parties on outbound clicks.
- `Permissions-Policy`: restricts browser features (camera, microphone, location) you do not use.

Missing headers do not expose a database by themselves. They are the cheapest defense layer an app has, most hosts add them with a few lines of configuration, and AI-generated deployments routinely ship with none. Fix at the platform level (host config, `_headers` file, framework config), not in app code.

Guided version: [the free security headers checker](https://proofforge.live/tools/security-headers-checker).

## 8. Test your CORS like a stranger's website

If your API answers cross-origin requests, check what it tells a foreign origin:

```bash
curl -si https://YOUR-APP/api -H "Origin: https://stranger.example" | grep -i 'access-control'
```

- Bad: `Access-Control-Allow-Origin: *` on JSON responses, or your test origin reflected back together with `Access-Control-Allow-Credentials: true`. The second one can expose authenticated responses to other sites.
- Fix: allow only your own origins, and never combine a reflected origin with credentials.

Guided version: [the free CORS checker](https://proofforge.live/tools/cors-checker).

## 9. Confirm HTTPS is enforced

1. Open `http://YOUR-APP` (plain HTTP). It must redirect permanently to HTTPS.
2. Scan your pages for `http://` script, iframe, or image URLs (mixed content). Browsers block some of it; all of it is a smell.
3. Fix at the host: force HTTPS, preserve paths and query strings, check for redirect loops.

## 10. Knock on the admin doors

Visit `/admin`, `/dashboard`, and `/api/admin` signed out.

- Good: a login screen, a redirect to one, or a 404.
- Worth a look: a working admin interface with no login in front of it. A response alone does not prove the route is unprotected (authorization may be checked server-side), but if a stranger can see real data or controls, that is a launch blocker.
- Never test with anyone else's credentials, and never try to bypass a login. Presence is the check.

## 11. Decode any Supabase token you find

If you find a JWT in your bundle and do not know what it is, decode it before you panic or relax. The middle segment is base64 JSON; the `role` claim tells you the truth: `anon` is the public role, `service_role` is the admin key that bypasses RLS entirely.

Guided version: [the free Supabase JWT role decoder](https://proofforge.live/tools/supabase-jwt-role-decoder) runs locally in your browser.

## After the checklist

- Fix in this order: leaked privileged key (rotate first), open table or database, exposed files, then the rest.
- Redeploy, then run the checklist again as a stranger. A fix you have not re-tested is a hope, not a fix.
- Want the whole thing in one pass, with the fix for your exact builder written out? [Run the free scan](https://proofforge.live). Want a standing check on every deploy? See the [GitHub Actions example](../examples/).
- If the app is already live with real users and you found an open table or database: close it now, then treat the data as disclosed and check your provider's access logs. Speed matters more than polish here.
