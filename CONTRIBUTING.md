# Contributing to ProofForge's open checks

The hosted scanner at [proofforge.live](https://proofforge.live) is a closed service. What is open here, under MIT, is the definition of what it checks: the rules in [rules/](rules/), the docs, the skill, the prompts, and the examples. A scanner whose checks are secret asks for trust; these ask for review. Contributions that make the checks clearer, broader, or harder to fool are welcome.

## What to contribute

**Rule improvements.** Each rule file states what the check fetches, what counts as a finding, and what does not. The most valuable contributions:

- A credential pattern the leaked-secrets rule misses, with evidence it is privileged when shipped to a browser (a public-by-design key is not a finding; the test is always privilege).
- A false positive: a case where the rule as written would flag something that is not an exposure. These are as valuable as new patterns; a scanner that cries wolf gets ignored.
- A sharper boundary: a case the rule currently calls inconclusive that can actually be settled from the public surface, or the reverse.

**Docs and examples.** Clearer explanations, a worked example, a fix guide for a builder not yet covered, a correction. Every claim in the docs must trace to the published methodology at https://proofforge.live/methodology or to a page on proofforge.live. Do not document capabilities the scan does not have.

**Prompts.** A prompt pack for a builder not yet in [prompts/](prompts/), following the same shape: authorization first, rotate before remove, rescan at the end, inconclusive stays inconclusive, private links stay private.

## The two rules every contribution must respect

1. **Public surface only.** A proposed check may only use requests an unauthenticated visitor could make. No logins, no credentials, no writes, no use of a discovered secret, no reading of database rows. If a check idea needs any of those, it does not belong in ProofForge, however useful it would be.
2. **Inconclusive is a result.** If a check cannot confirm exposure from the public surface, its output is inconclusive with the reason. Do not propose wording that rounds an unconfirmed signal up to a finding, or a blocked check down to a pass.

## How to propose a change

- Small fixes (typos, clarity, a broken link): open a pull request directly.
- A new pattern, a new check idea, or a boundary change: open an issue first using the rule suggestion template, with the evidence: what the check would fetch, what would count as a finding, what would not, and a public example or a description of one. Discussion first keeps the rule set coherent.
- A false positive report: use the false positive template. Include the rule, the situation, and why the flagged thing is not an exposure. Redact anything sensitive; never post a real credential, anyone's or your own, in an issue or PR.

## What not to contribute

- Scan results for apps you do not own, lists of vulnerable live apps, or any per-app vulnerability data. Aggregate, anonymized observations belong in discussion, never named targets.
- Capabilities marketing: features the hosted scan does not have, numbers it has not published, testimonials. The repo's honesty rules are the product's honesty rules.
- Changes to the hosted service itself. This repo does not contain the scanner; issues here are about the open checks, docs, skill, prompts, and examples.

## Style

Plain language, written for a builder who has never heard of row-level security. Short sentences over clever ones. If a term needs a glossary entry, link the [glossary](https://proofforge.live/glossary) or explain it inline.
