# HandoffMind — ContextCon (HackerEarth paste-ready)

Project name: HandoffMind
Theme: 02 Agentic support — Never Solve It Twice
One-liner: One agent's promise becomes every agent's memory, with the
decision trace to prove it.

## Problem
Support agents re-ask customers what a colleague already promised, because
context dies with the session.

## Solution
Agent A writes the promise + decision trace (who, why, source policy) to the
shared datapack. Agent B in a new session retrieves it before replying.
Demo shows both the hit (order A17) and the miss (unknown order).

## Use of Meko
<FILL AFTER REAL WIRING: datapack setup, MCP endpoint calls for memory
write/search, decision tracing, measured tokens saved vs baseline.>
Demo engine in this repo mirrors the datapack contract locally; Meko usage
is claimed only once the endpoint is genuinely connected.

## Links
- Repo: https://github.com/sdwous/handoffmind-contextcon
- Demo: https://sdwous.github.io/handoffmind-contextcon/
- Video (<5 min): <upload demo-video.mp4, paste link>
