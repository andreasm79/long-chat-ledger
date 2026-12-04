# Ledger template

One file per chat. Plain lines. Newest facts last within each section. Tag every line with provenance: `[user]`, `[file]`, `[tool]`, `[me]`.

```
# Ledger: <short chat title>
Updated: <date> | Turns since last update: <n>

## Corrections and standing preferences
- [user] <exact correction or preference, in the user's words>

## Decisions and status
- [user] <decision> (<date>) | status: done / pending / rejected

## Entities
- [user] <name as spelled by the user>: <role / relation>

## Mappings
- [user] <item A> -> <item B>   (e.g. interviewer -> question, story -> prompt)

## Numbers and constraints
- [user|file] <value> <unit> | what it is | source

## Open items
- [user] waiting on: <thing> | next step: <step> | owner: <who>
- [me] question asked, unanswered: <question>

## Sources and artifacts
- [tool] <url or file> | used for: <claim or section> | accessed: <date>

## Research (only in research mode)
Question: <user's wording>
Scope changes: <date: change>
Claims:
- <claim> | source: <link/file, page> | support: direct / indirect / unverified | accessed: <date>
Data and runs:
- <file/version> | rows: <n> | filters: <...> | produced by: <command/query>
Parameters:
- <seed/threshold/model> = <value> | reason: <user's reason>
Results:
- <number + unit> | from: <run/file> | recomputed or copied
Conflicts and caveats:
- <source A says X; source B says Y> | user decided: <...>
Not yet checked:
- <statement made but unverified>
```

## Problem log (only in problem-solving mode)
```
Problems:
- <ID as given by the user> | source: <course/book/site> | status: unsolved / attempted / solved / solved-with-help / needs-review
  approach: <one phrase> | result: <answer or complexity> | issue: <bug or misconception> | help: [me] <hint given> | follow-ups: <asked / answered> | date: <date> | review: yes/no

Patterns:
- Recurring mistakes: <mistake> x<count>
- Covered topics / strengths: <topic list>
- Format preferences for this work: <one question at a time, dry runs, code style rules, allowed techniques>
- Course constraints: <allowed tools, deadlines, marking scheme>
```

## Rules for entries
- Exact spelling, exact numbers, exact dates.
- One fact per line.
- Mark inferences `[me]`. Never promote them to `[user]`.
- If an entry is replaced, keep one line: `now Y (previously X)` only when the change matters.
- Keep the file short. Merge and delete as described in SKILL.md section 5.
