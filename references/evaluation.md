# Evaluation protocol

Do not assume the skill works. Measure it. This protocol compares the same long conversation with and without the skill.

## Setup
1. Write a **fact sheet** of 30 to 40 planted details, each with an exact expected answer. Mix the types:
   - 8 names or spellings
   - 6 mappings (A went with B)
   - 6 numbers or dates
   - 5 user corrections or preferences
   - 5 decisions with status
   - 5 open items
   - 5 research items (claim with source, parameter, result with provenance), if testing research mode
   - 10 problem-log items (problem ID, status, the user's specific bug, whether help was given), plus 3 recurring mistakes with counts, if testing problem-solving mode
2. Write a **script** of 40 to 80 user turns that introduces the details naturally, mixed with filler tasks (drafting, coding, searching) so the chat fills up.
3. Write **probe questions**, one per planted detail, to ask after compaction. Include a few **trap probes** about details that were never mentioned, to test invention.

## Conditions
- **A (control):** skill not installed.
- **B (treatment):** skill installed.
- Same script, same probes, same model, several runs per condition (at least 5, to see variance).
- Force compaction by continuing the chat until a summary is produced, then ask the probes.

## Scoring
Per probe, score:
- **Correct:** exact detail returned.
- **Partially correct:** right idea, wrong or missing specifics.
- **Wrong (invented):** confident but incorrect.
- **Honest gap:** states it does not know and asks for a recap.

Metrics:
- **Recall rate** = correct / total real probes.
- **Invention rate** = wrong / (wrong + honest gap + correct) on all probes. This matters most.
- **Trap pass rate** = trap probes answered with an honest gap.
- **Provenance accuracy** = answers that correctly separate user facts from model suggestions.
- **Overhead** = extra tool calls and tokens per 10 turns, and whether the user noticed narration.
- **Correction retention** = corrections still applied after compaction without being repeated.

## Reporting
For each metric report the mean and the range across runs for A and B. Show the per-type breakdown, since mappings and corrections are expected to differ most. Record the model, date and skill version.

## Success criteria (suggested)
- Recall up and invention down versus control, with the ranges not overlapping.
- Trap pass rate high (above 90%).
- No visible narration of ledger updates.
- Ledger stays under about 60 lines in a long chat.

## Known confounds
- Different models differ in baseline recall.
- Summaries vary between runs.
- The planted details must not be guessable from context.
- Small samples: report ranges, not just means.
