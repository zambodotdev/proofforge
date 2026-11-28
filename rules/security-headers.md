# Rule: missing security headers

**Fetches:** the response headers of the app's main page, as any visitor receives them.

**Finding:** absence of the baseline set:

- `Content-Security-Policy`: limits where scripts and resources may load from; its absence leaves injected content unopposed
- `Strict-Transport-Security`: keeps browsers on HTTPS after the first visit
- `X-Frame-Options` or the CSP `frame-ancestors` directive: stops other sites framing the app (clickjacking)
- `X-Content-Type-Options: nosniff`: stops browsers reinterpreting files as a different type
- `Referrer-Policy`: controls how much of the URL leaks to third parties on outbound clicks

**Not a finding:** a header deliberately set to a considered value that differs from a scanner's default preference. Configuration choices are reported as observations, not vulnerabilities.

**Why it matters:** headers are the cheapest defense layer an app has, most platforms add them with a few lines of configuration, and AI-generated deployments routinely ship with none. No single missing header exposes a database; together they mark an app whose deployment defaults were never reviewed, which correlates with the rules above firing too.
