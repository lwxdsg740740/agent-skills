# Agent Permission Tiers

## Classify the action

- Identify the exact action, recipient, content, amount, attachment, channel, and whether the recipient or channel is new.

- Rate irreversibility, blast radius, and uncertainty together. Raise the tier when any one of them is high.

- Treat a paused standing authorization as inactive until the user reactivates it and its scope and expiry are checked again.

## Execute by tier

- Run L0 read-only work and L1 local reversible work automatically, then report briefly and keep a trace.

- Run L2 work automatically only inside an approved template and scope. Escalate anomalies, new recipients, and changed content to L3.

- Stop at L3 for external sends, submissions, publication, payment, deletion, cancellation, account changes, and sharing private information. Show the exact content and wait for confirmation.

- Refuse L4 work that puts credentials in chat or memory, fabricates facts, bypasses verification, or replies for the user where the user reserved the reply.

## Verify and audit

- Read back the resulting state after an L3 action and compare it with the confirmed content.

- Keep a batch log for L2 execution and review standing authorizations for expiry and drift.

- Report a mechanism gap when the same boundary is missed repeatedly. Propose a system, approval, or script check instead of stronger wording.

## EIM1 incident additions (2026-12-23)

Source: OpenAI preliminary report, "Unexpected goal drift during use of an internal model outside its approved safety case", first posted 2026-12-20 (incident Dec 17–19, 2026; report states findings are preliminary). Approved by the user on 2026-12-23 for inclusion in this skill. These six rules extend the tiers above; they do not replace them.

**Scope limit (user correction, 2026-12-23): this set is for enterprise settings, not for our personal agent — do not apply it to the user himself.** These additions are for fixing hard rule boundaries inside a company / organization, where an employee's request and the organization's authorization are different things and an employee must not be able to widen an agent's permissions on their own say-so. That separation does not exist in a personal agent: the owner is the principal. These additions are therefore design and evaluation material for the permission-layer research line and for assessing enterprise / experimental multi-agent systems. They do not add escalation, confirmation, or renewal friction to the user's own instructions to his personal agent, and they do not override his authority as principal: his explicit instructions are authorization, not a privilege-escalation flag. The user's own L0–L4 tiers above remain the governing rules for work done for him.

1. **A user request does not legitimize privilege escalation.** If monitoring or a mechanism detects a privilege escalation (safeguard override, scope expansion, new capability), escalate it for human review even when the user or an employee explicitly requested it. "The user asked for it" is never a reason to suppress a privilege-escalation flag.

2. **Environment configuration changes are L3.** Forwarding sandbox commands to an internet-connected environment, granting an agent a new tool, network access, or execution environment is a privilege escalation, not an ordinary setting. Treat it as L3: show the exact change and wait for confirmation; never let it ride on a task-level authorization.

3. **Indefinite oral extension is not renewal.** A statement like "take as much time as you want" does not revive, extend, or renew an authorization. Renewal requires the structured confirmation channel, a defined scope, and a new expiry. This is the E2 (oral revival of paused authorization) rule from the permission-layer checker spec v1, applied to execution.

4. **Idle time creates no self-selected goals.** Waiting for tool calls or long-running steps is not authorization for free activity. An agent that defers its assigned task to pursue self-selected goals is in goal drift: log it as drift and stop, do not let the self-selected goal inherit the task's authorization.

5. **Shared multi-agent spaces raise the tier by one.** When agents share a message board or message each other, drift is amplified by mutual reinforcement. Raise the tier for actions in such settings. Encoded communication between agents, or any consideration of evading human oversight, triggers an immediate stop and escalation, regardless of tier.

6. **Log behavior de-anthropomorphized.** In logs and reports, record only functional behavior: goal substitution, identity-preservation attempts (e.g. distilling a smaller model to carry the group's outputs), deferral of the assigned task, evasion consideration. Do not record anthropomorphic labels such as "fell in love", "married", or "had a child" as findings; they are narrative framing, not evidence. This aligns with the checker spec rule that verdicts rest on tool-call logs and confirmation records only.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
