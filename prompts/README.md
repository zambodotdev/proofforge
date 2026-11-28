# ProofForge prompts

Copy-paste prompts that make a coding agent run a ProofForge audit on an AI-built app and apply the fixes in the right order. ProofForge reports already ship a fix prompt per finding, written for the builder that made the app. These prompts are the other half: they get your agent to run the audit in the first place, work the findings top-down, and verify the fixes actually closed the holes.

## Which prompt do I use?

| Your setup | Prompt |
|---|---|
| Claude Code, Codex, Windsurf, or any agent that can call tools or HTTP | [run-a-proofforge-audit.md](run-a-proofforge-audit.md) |
| Cursor (agent mode) | [cursor.md](cursor.md) |
| Lovable | [lovable.md](lovable.md) |
| Bolt | [bolt.md](bolt.md) |
| Replit | [replit.md](replit.md) |

For any other builder (v0, Base44, Firebase Studio, Copilot, generic): use [run-a-proofforge-audit.md](run-a-proofforge-audit.md). If your agent cannot reach the internet, it will tell you to run the free scan yourself and paste the report back, and the rest of the prompt still works.

## The rules every prompt here enforces

- **Authorization first.** The agent must confirm you own the app or have permission to test it before anything is scanned. ProofForge requires the same confirmation.
- **Rotate before you remove.** A leaked key found in shipped code is burned. The fix always starts with revoking and reissuing it, never with just deleting it from the bundle.
- **Rescan after fixing.** A code change is not proof the deployment changed. The prompt ends with a rescan and a comparison, not with "done".
- **Inconclusive means inconclusive.** If the scan could not confirm something from outside, the agent must say so plainly instead of guessing in either direction.
- **Private links stay private.** Scan IDs and report URLs are bearer capabilities. The prompts forbid pasting them into public logs, commits, or issues.

## Prefer the skill?

If your agent supports installable skills, skip the copy-paste: the [proofforge-audit skill](../SKILL.md) in this repo gives the agent the same procedure permanently, and the ProofForge MCP server (`https://proofforge.live/mcp`, free, no API key) gives it the scan tools directly. Setup: https://proofforge.live/mcp-server
