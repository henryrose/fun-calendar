---
name: events-status
description: Summarize the state of the fun-calendar watchlist — what's on the calendar, what's still being searched for, what hasn't been checked recently. Use when the user asks "what's the status of my events", "what's on the fun calendar", or "what's still being watched".
---

# events-status

Read-only. Produce a concise summary of `events.yaml`.

## Procedure

### 1. Read

Read `events.yaml`. Do not modify it.

### 2. Compute

For each event, classify by `current.status` and note `current.last_checked`. Today's date is the reference for staleness.

### 3. Report

Print a compact summary in this order:

1. **Totals** — one line: `N events watched: on_calendar=X, found=Y, searching=Z, skipped=W`
2. **On calendar** — for each `on_calendar` event: the name, target year, and the list of occurrences.
3. **Found but not on calendar** — for each `found` event: name, target year, occurrences, confidence, and source_url. This is where medium-confidence finds sit waiting for corroboration.
4. **Still searching** — for each `searching` event: name, target year, and `last_checked` (or "never").
5. **Stale** — events with `last_checked` more than 30 days ago, OR `current.year` in the past (year rollover hasn't run recently). Flag these as needing attention.
6. **By research group** — if any events share a `research_group`, list the groups and their member events so the user can see what's bundled.

Keep each section terse. One line per event unless there are multiple occurrences worth listing.

## Edge cases

- If `events.yaml` is missing or empty, say so and point at `/add-event`.
- If all events are `on_calendar` and nothing is stale, lead with "nothing to do" — the point of this skill is to surface action items.
