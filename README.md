# long-chat-ledger

A Claude skill that helps long and research-heavy chats keep their important details.

Long conversations are compressed into a summary, and small details (names, which item went with which, your corrections, exact numbers, sources) are the first things lost. Worse, the model may then fill the gap with a plausible but wrong detail. This skill makes Claude keep a short, structured ledger of key facts, tag where each fact came from, and say "I don't have that" instead of guessing.

It does not stop compaction. It reduces what is lost and prevents invention.

## What is inside

- `SKILL.md`: the instructions Claude follows (core rules, what to capture, research mode, when to write and read, where to store, how to resume, limits).
- `references/ledger-template.md`: the ledger layout with provenance tags.
- `references/rationale.md`: why details are lost and why each design choice exists.
- `references/evaluation.md`: a protocol to measure whether the skill works (recall, invention rate, trap probes, overhead).

## Install

1. Download `long-chat-ledger.skill` from the Releases page.
2. In Claude, add it as a skill if your organization allows it.

## Key ideas

- Capture details when they appear, not at the end.
- Tag every entry: `[user]`, `[file]`, `[tool]`, `[me]`. Only the first two count as the user's facts.
- Never fill a gap. Ask for a short recap instead.
- Research mode logs claims with sources, parameters, results with provenance, and an explicit "not yet checked" list.
- Problem-solving mode (coursework, exam prep, coding practice) logs each problem with status, the user's own bug, any help given, and counts recurring mistakes, so "what do I keep getting wrong" is answered from data.

## Status

The design is reasoned but not yet proven. Use `references/evaluation.md` to test it on your own setup and report results.
