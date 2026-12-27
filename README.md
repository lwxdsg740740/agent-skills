# agent-skills

A collection of field-tested agent workflow skills from a single-operator personal-agent practice. Each skill is a short, self-contained playbook that was written for — and refined against — real day-to-day work with a personal AI agent: getting unstuck without lowering the standard, gating actions by permission level, verifying work before calling it done, preparing decision items a human can actually decide on, auditing memory and third-party skills before trusting them, and QA-checking generated video frame by frame before it ships. They are published as-is, in the hope that other agent operators find the mechanisms useful enough to adapt.

## Skills

| Skill | What it does |
|---|---|
| [active_learning](skills/active_learning/) | When a task is stuck, a step fails twice, or you are about to lower the standard, check memory and existing skills first, then primary sources; verify and accumulate only accepted methods. |
| [agent_permission_tiers](skills/agent_permission_tiers/) | Classify an action by reversibility, blast radius, and uncertainty before executing, confirming, or refusing it. |
| [completion_gate](skills/completion_gate/) | Before reporting a multi-step task complete, reconcile goal, result, evidence, permission, and memory; verify on the layer the user actually uses. |
| [deadline_check_proactive_prep](skills/deadline_check_proactive_prep/) | Check official deadlines and formats, prepare the next draft in advance, and report only the changes that need the user. |
| [decision_ready_reporting](skills/decision_ready_reporting/) | Report progress, research, costs, and options one decision at a time, in plain language, with verified numbers and a clear decision to make. |
| [idea_s0_review](skills/idea_s0_review/) | Pin down the engineering problem, prior work, unsolved gap, entry point, and kill gates before building a new idea project. |
| [memory_credibility_audit](skills/memory_credibility_audit/) | Audit, import, merge, or GC agent memory so facts, speculation, corrections, and stale items stay distinguishable and traceable. |
| [skill_scout_audit](skills/skill_scout_audit/) | Find and audit community skills or agent workflows by provenance, maintenance, license, cost, and risk; report adopt / adapt / watch / reject without installing anything. |
| [video_frame_qa](skills/video_frame_qa/) | Extract timestamped frames and a contact sheet from generated or edited video, then inspect continuity, anatomy, text, composition, temporal defects, and audio-visual fit before adoption or publication. Includes an ffmpeg-based extractor script. |

## Install

Copy a skill folder into your agent's skills directory — take the whole folder (`SKILL.md`, `skill.yaml`, and any `scripts/`), not just the markdown file. Each skill is independent; install only the ones you want. Some skills reference a Muse-style workspace layout (a resident `MEMORY.md`, an `AGENTS.md` conventions file, connector and skill search tools); adapt those references to your own setup.

## Honest limits

These skills were written for one operator's workflow and encode that operator's approval and permission conventions — for example, which actions an agent may take on its own, which need item-by-item confirmation first, and which are never done. Treat those conventions as a worked example, not a universal standard: read each skill before adopting it, and adjust the thresholds and boundaries to your own risk tolerance. Several skills were adapted from MIT-licensed open-source projects; the source repository and license are credited at the top of each such skill.

## License

MIT — see `LICENSE`. Third-party-derived skills retain their original attribution lines in place.
