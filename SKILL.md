---
name: long-chat-ledger
description: Use in long, multi-topic, research-heavy or problem-solving chats (coursework, exam prep, many problems) to keep a structured ledger of facts, decisions, sources, problems and user corrections so details survive context compaction. Also use when resuming after a summary or when the user says "I already told you".
---

# Long chat ledger

Goal: when a chat is compressed into a summary, the details that matter are still recoverable, and nothing is invented to fill the gaps.

Why this works and why it fails: see `references/rationale.md`. Ledger layout: `references/ledger-template.md`. How to test the skill: `references/evaluation.md`. Read the template before the first ledger write. Read the others only when needed.

## 1. Core rules (always)

1. **Capture facts at the moment they appear.** A detail that is not written down at the time is the first thing lost in a summary. Do not wait for the end of a task.
2. **Record the user's words, not your reading of them.** Quote names, numbers, dates, links and corrections exactly. Mark your own inferences as inferences, or leave them out.
3. **Tag every entry with provenance.** `[user]` said directly, `[file]` read from an attachment, `[tool]` fetched by a search or connector, `[me]` your own advice or inference. Only `[user]` and `[file]` count as the user's facts. `[tool]` entries need a source link. `[me]` entries are never stored as the user's decisions.
4. **Never fill a gap.** If a detail is not in the ledger, memory or visible context, say it is unknown and ask for a one- or two-line recap. Do not reconstruct it from plausibility.
5. **Keep the ledger small.** Plain lines, no prose, no advice, no long explanations. If it grows past roughly 60 lines, merge or drop stale entries (see section 5).
6. **Stay silent about it.** Update the ledger without narrating, except when the user asks, or when you need a recap from them.

## 2. What to capture

Capture an item only if losing it would cost the user time, accuracy or trust. Priority order:

1. **Corrections and standing preferences.** What the user said you got wrong, and how they want answers (length, tone, format, banned approaches). These are the most expensive to lose because the user has to repeat them.
2. **Decisions and status.** What was chosen, sent, accepted, rejected, still pending. Include dates.
3. **Entities.** People, roles, teams, companies, courses, files, repos, versions, with the exact spelling the user used.
4. **Mappings.** Which item belongs to which: who asked which question, which story answers which prompt, which dataset feeds which figure, which result came from which run.
5. **Numbers and constraints.** Deadlines, times, limits, thresholds, parameters, units.
6. **Open items.** What the user is waiting on, what they must do next, questions you asked that are unanswered.
7. **Sources and artifacts.** URLs, file names, tool outputs you relied on, with what each was used for.

Do not capture: your own advice, long explanations, content that can be re-fetched cheaply, opinions you formed about the user, or anything sensitive the user would not want stored (identification numbers, financial account numbers, health or other private details unless the user asked you to keep them in a place they control).

## 3. Research mode (use when the chat involves analysis, literature, data or experiments)

In addition to section 2, record:

- **Research question and scope**, in the user's wording, plus any change of scope with the date.
- **Claims log.** Each factual claim you rely on: claim, source (link or file and page), how directly the source supports it (`direct`, `indirect`, `unverified`), date accessed.
- **Data and artifacts.** File names, versions, row counts, filters applied, and the exact command or query that produced each result.
- **Parameters and assumptions.** Seeds, thresholds, model versions, inclusion and exclusion rules, with the reason the user gave.
- **Results with their provenance.** Number, unit, which run or file it came from, and whether you recomputed it or copied it.
- **Disagreements and caveats.** Where sources conflict, and what the user decided about it.
- **Not yet checked.** Anything you stated but did not verify. List it explicitly so it is never presented later as established.

Rules specific to research:
- Never restate a number from memory of the chat. Re-open the ledger entry or the source file.
- If two ledger entries conflict, flag the conflict to the user instead of picking one.
- Distinguish "the source says X" from "I conclude X". Store them separately.

## 3b. Problem-solving mode (use when the user works through many problems: coursework, exam prep, coding practice, maths, labs)

Long problem sessions are where details vanish fastest, because dozens of similar items blur together. Keep a **problem log**, one line per problem, plus a short **patterns** section.

Per problem record:
- **ID or name** exactly as the user gave it (e.g. "LC 1413", "Sheet 3 Q4", "Lab 2 part b"), and the source (course, book, site).
- **Status:** `unsolved`, `attempted`, `solved`, `solved-with-help`, `needs-review`.
- **User's approach** in one phrase, and the final complexity or answer if there is one.
- **What went wrong**, if anything: the specific bug, misconception or missing step, in the user's terms.
- **Hints or help given**, so you can tell later whether the user solved it alone. Mark these `[me]`.
- **Follow-ups asked** and whether the user answered them.
- **Date**, and a review flag if the user wants to revisit it.

Patterns section (update, don't append endlessly):
- **Recurring mistakes** with a count (e.g. "return instead of continue in BFS loop x3").
- **Strengths** the user has shown, and topics already covered, so you do not re-teach them.
- **Format preferences** for this kind of work (one question at a time, dry runs, step-by-step, style rules such as banned constructs, naming or brace style, allowed techniques for graded work).
- **Constraints from the course**: allowed tools, techniques taught, deadlines, marking scheme, if the user gave them.

Rules specific to problem solving:
- When the user asks "which ones were hard", "what do I keep getting wrong" or "what's left", answer from the log, not from impression.
- For graded work, never record or reuse a solution as if the user wrote it when you wrote it. Tag it `[me]`.
- Do not paste whole solutions into the ledger. Keep the one-line approach and the user's own bug or lesson.
- When the user restates the same mistake, increment the count instead of adding a new line.
- At the end of a session, offer a short review list: unsolved items, needs-review items, and the top recurring mistakes.

## 4. When to write and read

**Write** at these checkpoints:
- the user gives a name, date, number, decision, link or correction;
- a task or subtask finishes;
- the topic changes;
- you fetch a source you will rely on;
- the chat is long or heavy (many turns, large pastes, many drafts), at least every 10 to 15 turns;
- the user shares a file you will need later: record what it is and the key items from it, not the whole content.

**Read** at these points:
- before answering a question about an earlier detail;
- before restating any name, date, number or earlier decision;
- at the start of the first turn after a summary;
- before producing a final deliverable (check it against the ledger).

## 5. Where the ledger lives

Use the first option that is available:

1. **A notes file** in the working directory (e.g. `ledger.md`) when you can write files. Keep one file per chat. Send it to the user when they ask or at the end of a research task.
2. **Memory tools** when available and the user asks you to remember something, or a fact is clearly long-lived. Memory is for facts about the user and their ongoing work, not for the transient state of one task.
3. **In the reply**, as a compact list, when you can do neither. Offer once: "Want a short recap of the key details to paste into a new chat?"

Maintenance:
- **Merge** duplicates and keep the newest value, with "previously X" if the change matters.
- **Delete** entries that are finished, superseded or no longer relevant.
- **Never delete** corrections, open items, or research claims still in use.
- If the user asks you to forget something, remove the line entirely.

## 6. Resuming after a summary

1. Read the ledger or the summary first. Treat everything the summary lacks as unknown.
2. If the user refers to something you cannot see, say so in one line and ask for a short recap. Example: "I don't have the details of that round any more. What did he ask and where did it go wrong?"
3. If the user clearly points to a past chat, search it, open at most the one or two best hits, and name the chat you answered from.
4. Rebuild the ledger from whatever the user gives you, tagged `[user]`.
5. Do not claim a detail was "remembered". Say where it came from.

## 7. Output discipline

- Answer the user's question first. The ledger supports the answer; it is not the answer.
- Keep recaps to what changed or what is missing.
- When the user asks "what do you have on X", answer from the ledger and state what is unknown.
- Never present a `[me]` or `[tool]` entry as something the user said.

## 8. Limits

This skill does not stop compaction and does not give you memory you do not have. It reduces loss and prevents invention. It cannot recover details that were never recorded and are not in visible context. State that plainly when it applies.
