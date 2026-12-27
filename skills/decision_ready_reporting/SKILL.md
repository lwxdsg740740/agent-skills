# Decision-Ready Reporting

## Reconcile the queue against the latest user word first

- Before listing pending decisions or reporting progress, check every item against memory and the user's decisions in other chats from the same day. Remove items the user already decided, completed, or closed, and do not reintroduce a closed item even as an aside. A queue assembled from older notes makes the user decide the same thing twice.

- When sources disagree about an item, let the user's most recent own words win over summaries, boards, and earlier reports, and note the date of that decision in your working notes so the next queue starts from it.

- Record a deferral at the weakest strength the user's exact wording supports. Not now or skip this one means skipped this round, parked means only an explicit park, and closed means only an explicit stop. Never upgrade a skip into a park or a park into a closure in memory, a queue, or a report, and quote the user's words when you record the status. Ask one short scope question when the strength is ambiguous and the difference changes what happens next.

## Present one decision at a time

- Open a progress report or decision item with its status in plain words, such as done, still running, waiting on the user, or blocked, before any detail. The user should never have to ask whether the work is finished or what the current situation is.

- When the decision is about a system or experiment the user has not yet confirmed they understand, lead with one plain sentence saying what the thing is and what this decision guards, plus a concrete example, before the exact list, the architecture, or the cost table. A precise list delivered before the concept forces the user to ask for the explanation the report should have opened with.

- Split a list of pending decisions into single items and present one item, then wait for the user's decision before presenting the next, unless the user asked for the whole list at once.

- Then state the decision itself in one plain sentence, and give the recommendation and what each option costs or risks.

- Keep the full report or source document as the archive and give the short decision version in chat. Link or attach the archive instead of pasting its density into the message.

## Make numbers graspable before showing formulas

- Translate every load-bearing number into a concrete count, a comparison, or a short metaphor before giving the formula or the abstract term. A bare ratio, percentage, or threshold is not yet an explanation.

- Define any jargon, abbreviation, verdict word, or internal label in plain language at its first use in this message, before using it to carry a conclusion, even when it was defined in an earlier chat or on an earlier day. Scan the draft before sending, including infrastructure terms that feel too basic to define and stage numbers, section numbers, and item codes, and expand each first use inline in the same sentence with a short plain phrase for what it does. A term or bare label the user has to stop and ask about has already broken the decision flow.

- Check the current real constraints the recommendation depends on, such as place, budget, time, and access, against memory or the user before presenting a realistic plan. Label anything unverified as an assumption and keep the dream version separate from the version executable now.

## Separate what was checked from what only the user can decide

- State plainly which claims an independent checker or external model actually verified, covering consistency, evidence, and arithmetic, and which parts are draft conventions, estimates, or value choices that no checker can settle.

- Verify each material claim from an external model or subagent yourself before relaying it. Report the source model and tier when the user tracks quota, and never present a relayed opinion as a verified conclusion.

- Recompute every cost, total, and threshold comparison from its unit inputs before reporting it, and compare the result against any red line or budget it is claimed to sit under.

- Correct a wrong number in its source document with a visible correction note, then read the corrected source back. Fixing only the chat message leaves the wrong number alive for the next reader.

## Fact-check packs and live sources before they leave the chat

- Before sending a context pack to an external model or reviewer, list its load-bearing facts, such as the user's current stage, place, dates, current costs, and project status or next step, and check each one against memory and the latest measurement. A pack assembled from older files carries their errors into every conclusion built on it.

- Search the pack and any live board or data source it draws from for superseded numbers and stale status lines before sending or reusing them. Keep a superseded value only where it is explicitly labeled as historical, never as the current figure.

- When a checker catches an error in your own pack, fix the pack and every live copy that carries the same fact, read the corrected sources back, and say which of the checker's conclusions depended on the wrong fact and whether they still stand.

- State in the pack what material is included, what was deliberately left out, and which items the user has already decided. A checker that cannot see the boundary faults the work for missing material it was never sent, and treats an already-decided item as a new decision, and both verdicts waste the check.

## Use the designated external check to catch drift

- When the user has designated an external checker for decision items or progress nodes, send each item through that check before reporting it, and attach the checker's opinion to the report. Do not skip the check because the item looks routine, since drift enters through routine wording.

- Match the checker strength to the stakes. Material about to freeze, or a decision that locks numbers or wording, goes to the strongest checker tier available or to two independent checks by default. Treat a low tier pass on such material as screening only, say so in the report, and do not present it as a freeze grade pass.

- Brief the checker to hunt drift specifically. Ask whether any conclusion is graded stronger than its evidence, such as an observation stated as a cause or a copy matching its source stated as proof nothing changed, whether qualifiers from wording the user already decided have been dropped in a summary, and whether the same figure or status is stated differently across the approved documents the item draws on.

- Fix drift the checker catches in the deliverable itself before reporting, or register it for the next approved revision when the document is frozen, and say in the report what was corrected. Reporting the catch without fixing the wording leaves the drifted version as the one later sessions read.

- Before delivering any report about material the user will judge blind, check that the report does not quote the answer text or reveal which side is which, and hold such a report until the judging is done. A progress report that leaks the answers destroys the evaluation it is reporting on.

## State the scope and form of the deliverable

- Do not build a Space, page, or card for research or a summary unasked. Offer one when a visual would genuinely help and build it only after the user accepts, since an unasked finished page is a burden to review and delete, not a bonus.

- Say up front whether a summary or export is condensed or complete, and name the main layers left out, so the user never has to ask whether that was everything. When a requested format forbids extra text inside the deliverable, put the scope note in a separate short message around it and keep the deliverable itself clean.

- Write every choice in the message body with its number or letter and what it means, even when an options widget is also shown. Treat the widget as a supplement, since it may not render on the user's device, and make sure a reply of just the number or letter is enough to proceed.

## Close with the exact decision needed

- End each item by naming the one decision the user needs to make and the options in the user's own terms, so a short reply such as a number or a yes settles it.

- Treat a request to continue, or a click through to the next item, as permission to proceed and not as proof the previous item was understood. When understanding matters, ask one short check question before building on it.

- Record each decision where later sessions will find it before moving to the next item, including what was sealed, deferred, or left for a later gate.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When the user accepts a visual or says a plan is hard to follow in text, keep it to a skeleton diagram or chart of the core structure and put the detail in the archived report.

- Run the completion checks in `completion_gate` before reporting a multi-step task as done. This skill governs how a decision is presented, not whether the work is complete.
