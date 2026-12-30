---
type: log
project: workspace
status: current
updated: 2026-01-01
summary: "List of things the AI failed at, with the cause, for a newer model to try again."
aliases:
  - failures
  - things the AI could not do
---

# Retry With New Model

**Last retried with:** (model name). When a newer model runs, offer one retry pass, then update this line.

**How to add:** one row per failure, the same day. **Cause** is one of: `model` (not good enough yet, worth a retry), `tool` (missing or broken tool), `rule` (a plan, login or safety block, so a new model won't help). When something gets solved, move its row to Solved.

## Open

| Date | What was wanted | What was tried and what happened | Cause | Model | How to re-test |
|---|---|---|---|---|---|

## Solved

| Date | What | Solved by |
|---|---|---|
