# Rationale

## The problem
A chat has a limited working window. When it fills, earlier turns are replaced by a short summary written without knowing which details will matter later. The summary keeps the main storyline and tends to drop low-salience specifics.

## What is lost first (and why)
| Lost detail | Why it goes |
|---|---|
| Mappings (which item went with which) | Summaries list items, not their pairings |
| Exact wording, spelling, numbers | Summaries paraphrase |
| User corrections | They look like noise once fixed, but the user still expects them to hold |
| Unresolved questions | Not part of the storyline |
| Provenance (who said it, where it came from) | Summaries merge sources into one voice |
| Details of rejected options | Treated as irrelevant |

## What goes wrong afterwards
1. **Silent invention.** The model fills the gap with a plausible detail and states it confidently.
2. **Source blending.** The model's own suggestion is later recalled as the user's decision.
3. **Repeated work.** The user must restate preferences and facts.
4. **Stale numbers.** A figure is repeated from memory of the chat instead of from its source.

## Design choices in the skill
- **Write at the moment of capture**, because anything not written is subject to summarisation.
- **Provenance tags**, so recall can separate user facts from model inferences and fetched content.
- **Small, structured ledger**, because a short structured list survives summarisation better than prose and is cheap to re-read.
- **Priority order**, with corrections first, because they are the most expensive to lose.
- **Gap rule** ("never fill a gap"), because invention is the most damaging failure.
- **Research mode**, because research adds claims, sources, parameters and results that must be traceable and reproducible.
- **Storage ladder** (file, then memory, then reply), because availability of tools varies.

## What the skill cannot do
- It cannot stop the window from filling or the summary from being written.
- It cannot recover details that were never recorded.
- It depends on the model following the instructions consistently. Its reliability must be measured, not assumed (see `evaluation.md`).
