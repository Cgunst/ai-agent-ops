# Autonomy tiers

On December 22, 2026, I approved two tiers for new work. I didn’t release earlier holds. A work order can authorize a specific change in advance. That’s an approval, not a third tier.

## Tier A: proceed and report

The agent can investigate through approved read-only interfaces, compare reports and prepare documentation. For a reversible change, I require four safeguards:

1. Save the original state, or record that the item didn’t exist.
2. Write down how to undo this particular change and check that the agent already has permission and access to do it.
3. Check the result immediately. Test both the new behavior and what worked before. If either fails, undo the change and check that the original behavior is back.
4. Keep a copy of anything the change replaces or removes.

These rules can cover work inside a virtual machine or container and the agent’s own scheduled read-only checks. Before removing one of those checks, it must save the job definition. If [a guardrail](guardrails.md) requires my approval, it takes precedence over Tier A.

## Tier B: prepare and ask

If a guardrail requires my approval, a safeguard is missing or the classification is unclear, the agent stops before acting. It brings me one request with the proposed actions, risks, checks and recovery steps. Silence and expired requests don’t count as consent.

For example, the agent can compare two reports on its own. It needs my approval to change network settings or restore a backup, even if it could reverse the change. An explicit work order covers only the actions I named.

## What approval cannot change

A prohibition takes priority over both tiers. The agent must respect excluded systems, use the approved access route and leave safety checks in place. I can authorize a [public review branch](limiting-github-access.md). I can’t authorize the agent to bypass a secret scan or force a push.
