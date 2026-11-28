---
name: False positive
about: Report a case where a ProofForge rule or report flagged something that is not an exposure
title: "[false positive] "
labels: false-positive
---

## Which rule or check?

<!-- leaked-secrets, supabase-exposure, firebase-exposure, security-headers, or another check from the methodology -->

## What was flagged?

<!-- Describe the situation: the kind of app, the pattern or response that triggered it. Redact anything sensitive. NEVER paste a real credential, a private report link, or data from an app you do not own. -->

## Why is it not an exposure?

<!-- What makes this safe: a public-by-design key with its restrictions intact, deliberately public content, a considered configuration choice, an HTML fallback page, or another reason. -->

## What should the rule say instead?

<!-- A proposed boundary: the condition under which this case is a finding, an observation, or inconclusive. -->
