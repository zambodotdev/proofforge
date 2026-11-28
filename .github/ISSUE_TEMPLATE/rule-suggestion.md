---
name: Rule suggestion
about: Propose a new check pattern or a sharper rule boundary for the open ProofForge checks
title: "[rule] "
labels: rule-suggestion
---

## Which rule does this touch?

<!-- leaked-secrets, supabase-exposure, firebase-exposure, security-headers, or a new rule -->

## What should the check fetch?

<!-- Only public-surface requests an unauthenticated visitor could make. No logins, no credentials, no writes. -->

## What counts as a finding?

<!-- Be precise. For a credential pattern: what makes it privileged rather than public-by-design? -->

## What does NOT count as a finding?

<!-- The false-positive boundary. If you cannot name one, the suggestion is not ready. -->

## What should the result be when it cannot be confirmed from outside?

<!-- The expected answer is "inconclusive, with this reason". Say what the reason would be. -->

## Evidence or example

<!-- A public example, documentation link, or a description of the pattern in the wild. Never post a real credential or a scan result for an app you do not own. -->
