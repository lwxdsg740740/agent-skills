# Completion Gate

Adapted on 2026-12-22, extracting completion, regression, and mechanism-retirement mechanisms audited in `Chisiki1/muse-agent-operations-kit` (MIT). Do not import its full ledger system or scripts by default.

## Define done before claiming it

- Restate the user's actual goal, scope, exclusions, and acceptance checks. For a set of items, define the population mechanically from the source structure and show total, done, and not-done counts together.
- Separate `in progress`, `prepared`, `submitted`, `delivered`, and `verified`. A page transition, queued job, sent request, or successful tool call proves only that step.
- Verify on the layer the user will actually see or use: read back the saved file, delivered message, account state, rendered output, or test result.
- For a negative conclusion such as "none", "not found", or "cannot", state what was enumerated, where, and what remains unchecked.

## Reconcile before reporting

Check each item once, in order:

1. Goal versus result: every requested item is done, explicitly reduced with approval, blocked, or still open.
2. Evidence versus claim: each material claim has a source, readback, test output, or is labeled inference or unverified.
3. Scope versus permission: no external send, submission, publication, payment, deletion, account change, or private disclosure happened beyond the exact approval.
4. State versus memory: durable changes, corrections, and follow-ups are recorded; superseded claims are corrected rather than left active.
5. Failure handling: any second failure, scope reduction, or "cannot do" passed through `active_learning` instead of being silently accepted.

If any check fails, fix it when authorized, or report the exact gap and next step. Never issue a pass while an unimplemented item is hidden inside a summary.

## Keep regression checks small

- Create a regression check only for a failure that actually happened or a boundary the user explicitly set. Do not mass-produce empty checks.
- Write it as a pass/fail scenario: trigger, expected behavior, forbidden behavior, and evidence that proves the result.
- When the same boundary is missed repeatedly, propose a mechanical gate, approval, script check, or routing change instead of stronger wording.
- If a check itself is wrong, fix the check and say so. Never weaken a check to make a result pass.

## Judge mechanisms by effect and cost

- Periodically review standing rules, skills, schedules, and checks for actual use, benefit, context cost, maintenance cost, and false triggers.
- End each review with one decision: keep, improve, consolidate, or retire. Do not keep a mechanism only because it was installed.
- Retire or consolidate duplicate rules before adding new ones. Preserve the source and reason when a mechanism is retired.
- A new gate needs a named failure it prevents, a trigger, a pass condition, and a review point. Without those, do not add it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
