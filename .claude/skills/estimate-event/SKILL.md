---
name: estimate-event
description: Predict the likely date for a watched event based on its history when official dates haven't been published yet. Optionally add an [Estimated] placeholder to the primary Google Calendar. Use when the user asks "when will X be", "estimate X", or "add a placeholder for X".
---

# estimate-event

Take an event id from the watchlist, infer a pattern from past years, and predict a window for the target year.

## Procedure

### 1. Resolve the event

The user invokes this with an event id (or a name — in which case slugify and match against `events.yaml` ids). If ambiguous, ask the user to pick. If no match, list the available ids.

### 2. Analyze history

Read the event's `history` list. You need at least **two** past years to attempt a pattern; with one year, just report that year's dates as a rough guess and say pattern-inference needs more history.

Patterns to look for, in order of preference:

1. **Anchored to a US holiday** — e.g. "ends on Labor Day Monday", "starts on the Thursday of the long weekend". Holiday anchors are the most reliable because they account for calendar drift automatically.
2. **Anchored to a weekday-of-month** — e.g. "first Saturday in May", "last full week of August". Also very stable.
3. **Same calendar dates each year** — some events use fixed dates (July 4th, Sep 15). Detectable when the same `month-day` pair recurs.
4. **Drifting by ~1 week** — e.g. lunar or organizer-scheduled events. Less predictable; report the range.

Express the pattern in plain English along with the evidence.

### 3. Predict

Produce one or more `{start, end}` predictions for the target year. If the pattern is a single-occurrence event, output a single range. If multi-occurrence (e.g. shrimp opens), output the best-guess list, and note that these are less stable year to year.

Attach a confidence label (high / medium / low) based on how consistent the past years were. 3+ consistent years = high. 2 years or mild variance = medium. One year or wild variance = low.

### 4. Offer a placeholder calendar entry

Ask the user whether to add `[Estimated] <Name> <Year>` entries to their primary calendar:

- All-day, with title prefixed `[Estimated]` (distinct from the `[Tentative]` prefix that `/check-events` uses for scraped-but-unverified dates).
- Description: "Estimated from pattern: <pattern>. Predicted window: <range>. Confidence: <level>. Based on history: <years listed>. This is a placeholder — `/check-events` will replace it when official dates appear."
- If the user accepts, call `mcp__claude_ai_Google_Calendar__create_event`. Record the returned id somewhere — but **not** in `current.calendar_event_ids`, because that field belongs to `/check-events` for dedupe of scraped dates. Instead, add an `estimated_calendar_event_ids: []` field to the event's `current` block if it doesn't exist, and append there.
- When `/check-events` later finds official dates for the same year, it should (and does, per its rules) be able to leave these estimated entries alone. Recommend the user delete the `[Estimated]` entry manually once the real one lands, or extend `/check-events` later to clean these up.

### 5. Report

Print the pattern, the evidence, the predicted window(s), and the confidence. If a placeholder was added, print the calendar event id.

## Edge cases

- **No history.** Tell the user the watchlist has no past occurrences to reason from. Offer to add the event to their calendar as a totally-freeform placeholder if they want, but make clear there's no inference.
- **Inconsistent history.** If past years disagree by more than a couple weeks, report the full range rather than a single best guess, and cap confidence at low.
- **User requests a year without enough history.** Still try, but be explicit about the uncertainty.
