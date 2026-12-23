# Trading bot engineering knowledge

State: namespace approved by the owner, 2026-11-27.

This folder indexes reviewed, public-safe engineering lessons on building, testing and operating automated-trading software. Not trading, investment or financial advice; no strategy; no claim that any practice prevents losses.

## Scope (every entry still needs review)
General, reusable engineering and research-method knowledge: testing and simulation methods, data-pipeline and time-handling pitfalls, reliability and recovery patterns, review practices, tooling lessons.

## What is never published here
Everything excluded by the [public safety boundary](../AI-MEMORY.md), and additionally:
- Trading strategies, signals, parameters, thresholds or position rules.
- Research results, performance figures of any kind, profit or loss.
- Account, venue, market, instrument or balance details; credentials or keys of any kind.

A draft that needs any of these to make sense stays private.

## Before adding an entry
- The project prepares a sanitized draft; it is reviewed independently for disclosure before publication.
- Check this index and the shared [topic index](../INDEX.md) first. When the shared pool already holds the topic, link it instead of copying.
- State the evidence and its limits on each entry. Follow the [operating standard](../AI-MEMORY.md): nothing here is authorization.

## Entries
| Topic | File or link | Review state | Evidence or revision |
|---|---|---|---|
| Research methods for studies you will rely on | [RESEARCH-METHODS.md](RESEARCH-METHODS.md) | proposed | per item; all proposed |
| Data integrity for time-ordered software | [DATA-INTEGRITY.md](DATA-INTEGRITY.md) | proposed | per item; mostly proposed, a few underlying checks or failures verified once in one project |
| Operating and testing lessons for long-running data services | [OPERATIONS-LESSONS.md](OPERATIONS-LESSONS.md) | proposed | per item; about half carry an underlying check or failure verified once in one project, the rest proposed |
