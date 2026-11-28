# How ProofForge is different

Most security scanners were built for security teams auditing codebases they own. ProofForge was built for a different person: the builder who shipped an app with an AI tool this week and has never heard of row-level security. Five design choices follow from that.

## 1. Public surface only, by architecture

ProofForge takes a URL, not a repository. It reads what any visitor's browser can reach: pages, client bundles, response headers, and the public endpoints the app itself exposes. It cannot see your source code, your environment files, or your dashboard, because it never asks for them.

That is a security property, not a limitation. Handing a scanner your repo and your secrets to check whether your secrets leak is a strange trade. ProofForge proves exposure the way an attacker would find it: from outside, with nothing but the address.

## 2. No account, no upload, nothing retained to breach

There is no signup and no code submission. The scan runs against the live public app. A scanner that collects source code becomes a target; a scanner that only ever touches public surfaces has nothing of yours to lose.

## 3. Built for the AI-builder failure set, not the enterprise checklist

Enterprise scanners test hundreds of categories, most irrelevant to a Lovable, Bolt, Replit, or v0 app. ProofForge tests the failures this class of app actually ships: privileged keys in client code, Supabase tables readable because RLS is off, Firebase databases with public rules, and missing headers. Depth on the real failure set beats breadth on a generic one. The studied evidence for the set: CVE-2025-48757, 170 of 1,645 Lovable apps with exposed data.

## 4. Inconclusive is an answer

When the scan cannot confirm a finding from the public surface, it says **inconclusive** and says why. It does not round up to a vulnerability for drama or round down to silence for comfort. A builder who gets a false critical learns to ignore the tool; a builder who gets an honest "could not confirm" learns where to look. Every scanner makes this choice. ProofForge makes it in the open.

## 5. The fix is part of the product

A finding without a fix is homework. Each ProofForge finding ships with the concrete correction, written for someone who will paste it back into their AI builder: enable RLS and add this policy, rotate this key and move it behind a server function, replace these database rules, add these headers. The first fix is free, because the first fix is the one that closes the hole everyone can already walk through.

## What ProofForge is not

It is not a penetration test, not a compliance audit, and not a substitute for either once an app handles serious money or serious data. It is the check that catches the open door before the internet finds it, which for AI-built apps is the failure that actually happens.
