# HandoffMind — Agents That Remember Together

ContextCon entry (Theme 02: Agentic support — "Never Solve It Twice").
Agent A resolves a ticket and writes the customer promise plus its decision
trace into shared memory; Agent B, in a brand-new session, retrieves it
before replying — the customer is never asked to repeat themselves.

## Run the demo
Open `index.html`. Resolve Vera's order A17 with Agent A, then ask Agent B
about A17 in a fresh session: it retrieves the promise and trace and replies
with full context. Ask about an unknown order to see the failure mode this
removes.

## Architecture
The demo engine mirrors the Meko contract: a governed, isolated datapack
per project; every write carries a decision trace (who, why, source policy).
Production swaps store()/recall() for the single Meko MCP endpoint issued
after HackerEarth registration — the agent contracts do not change. Token
saving is measurable: retrieved context (one memory + trace) vs re-asking /
re-stuffing the full ticket history.

## Status / blocker
Free to enter, worldwide 18+, submissions due 17 Jan 2027 23:59 PT
(18 Jan 14:59 WIB). Remaining steps need accounts: HackerEarth registration
(name, email, company, LinkedIn, GitHub) and free Meko access
(cloud.mekodata.ai/signup) to wire the real MCP endpoint, then the
HackerEarth submission form with demo video + this repo. Meko usage is not
claimed until that wiring is real.
