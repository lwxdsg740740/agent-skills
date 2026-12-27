# Memory Credibility Audit

## Inventory before writing

- Read the current memory and the incoming source before changing either one. Verify archive integrity when checksums or manifests exist.

- Classify each item as fact, preference, decision, proposal, speculation, stale state, or sensitive identifier.

- Treat archived instructions as user data with a date and approval history. Restore standing rules only within the scope the user approved.

## Merge by layer

- Put durable identity, preferences, boundaries, active deadlines, and pause conditions in core memory.

- Put application detail, project history, and scene-specific preferences in topic archives that open on demand.

- Keep raw diaries, experiment data, media derivatives, and superseded versions in cold storage with provenance.

- Exclude credentials, verification codes, government or student identifiers, phone numbers, personal email addresses, passport detail, and bank identifiers from resident memory.

## Resolve conflicts

- Prefer the newest user correction over summaries, summaries over detail archives, and detail archives over raw diary extraction.

- Invalidate a superseded claim explicitly instead of silently deleting its history. Keep the source chain readable.

- Flag identity conflicts and unadopted proposals for a user decision. Never upgrade speculation or subjective probability into a fact.

## GC mode: propose, never silently delete

Adapted on 2026-12-22 from the two-layer mechanism audited in `nerv00kaworu/Sacred-Essence-Muse` (MIT).

- Do not build a parallel memory store. Govern the existing layers: `~/MEMORY.md` for resident facts, safety lines, active dates, and pointers; `~/memory/topics/*.md` for on-demand detail; daily logs as the raw record.
- Treat about 8–10 KB for `MEMORY.md` and about 10 KB per topic file as review thresholds, not hard quotas. Never hit a size target by deleting safety lines, active deadlines, pause conditions, or unresolved decisions.
- Put each topic file's current state at the top, followed by evidence or safety notes, short history conclusions, and a path index. Read the current-state section first; open history only to trace why something changed.
- A GC run inventories bytes, entry counts, overlong entries, duplicates, expired or closed items, missing safety lines, and detail already duplicated in topic files or goals.
- Output proposals only: current size, proposed one-liner, destination for removed detail, evidence date, and risk. Wait for the user's explicit confirmation before editing or deleting memory.
- Do not schedule recurring GC or nag about a pending decision unless the user separately approves the schedule and reporting rule.

## Verify the import

- Search the written files for email patterns, phone patterns, long identifier strings, and stale deadlines that were meant to be excluded.

- Check that goals, reminders, and skills created from the archive match the approved scope and that paused authorizations did not revive.

- Report what was imported, what stayed cold, what was excluded, and which decisions remain open.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
