# Changelog

Each change is a small step: bump the last number (1.2.0 → 1.2.1). Bigger bumps are for a rewrite of the skill.

## 1.2.1 — 2026-12-03

- Evidence: with no screen, stop and ask to render it or for a screenshot; a code-only review is no longer allowed.
- Walk: the walk is a written table (state, main control, next move, reachable), and it is a required part of every review.
- README: the skill is for any agent, not only Claude Code.

## 1.2.0 — 2026-12-03

- Evidence: screenshot measurements stand on their own; re-verifying against code leaves screen findings in place.
- New "The review you present" section: every review and revision carries the purpose line, the ranked issues, and the space table (or the unchecked line).

## 1.1.0 — 2026-12-03

- Walk: every job the purpose names is walked as its own flow, plus the switch between jobs.

## 1.0.0 — 2026-12-03

First release.

- Before the task: purpose with a quoted feature-level source (app-wide purpose does not count), what is lost, the real screen as evidence.
- Review: walk the flow through time, every element answers to the purpose, space measured from pixel heights, fixes in the app's design language, ranking with flagged space blocks among the purpose breakers.
- Conduct: a rejected answer is followed by a question; every check works from the purpose.
