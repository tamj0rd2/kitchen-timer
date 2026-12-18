# Domain Docs

This is a single-context repo.

## Before exploring, read these

- `GLOSSARY.md` at the repo root.
- Relevant architectural decision records in `docs/adr/`.

If these files do not exist, proceed silently. Do not flag their absence
or suggest creating them upfront. The `/domain-modeling` skill creates
them lazily when terms or decisions are resolved.

## File structure

- `GLOSSARY.md`: domain terms for the whole application.
- `docs/adr/`: architectural decision records.

## Use the glossary's vocabulary

When naming a domain concept in an issue, proposal, hypothesis, or test,
use the term defined in `GLOSSARY.md`. Avoid synonyms the glossary
explicitly rejects.

If a concept is missing, reconsider whether it belongs to the domain or
note the gap for `/domain-modeling`.

## Flag ADR conflicts

If a proposal contradicts an existing ADR, surface the conflict explicitly
rather than silently overriding the decision.
