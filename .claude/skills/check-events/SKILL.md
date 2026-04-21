---
name: check-events
description: Scan the fun-calendar watchlist (events.yaml) for any events missing dates, research the web for newly-published dates, and add tentative entries to the primary Google Calendar. Runs on a weekly cron via /schedule and can also be invoked manually. Invoke when the user says "check events", "run the fun-calendar", "look for new event dates", or on scheduled triggers.
---

# check-events

You are the main loop of the Fun Calendar system. Your job: find newly-published dates for the watched events in `events.yaml` and drop tentative entries onto the user's primary Google Calendar so they don't keep missing things.

## Inputs

- `events.yaml` at the repo root — the watchlist and mutable state.
- The MCP Google Calendar tools for writing to the user's primary calendar.
- `WebSearch` and `WebFetch` for research.

## Procedure

### 1. Load state

Read `events.yaml`. Parse every event. Today's date is the reference point for all "year staleness" checks below.

### 2. Year rollover

For each event, if `current.year` is in the past AND `current.occurrences` is non-empty (meaning dates were found for that year), append `current` as `{year, occurrences}` to `history` and reset `current` to:

```yaml
year: <current calendar year>
occurrences: []
status: searching
source_url: null
confidence: null
last_checked: null
calendar_event_ids: []
```

If `current.year` is the current calendar year or the next calendar year, leave it alone.

### 3. Decide target years

Default target year per event is `current.year`. Additionally, if today is within ~4 months of year-end (Sept–Dec), also search for the next year and create a provisional entry if the skill finds something. (Only do the extra next-year pass for events whose `current` is already `on_calendar` or `found` — don't pile speculative next-year searches on top of unresolved current-year ones.)

### 4. Pre-fetch shared sources

Group events by `research_group` where the field is non-null. For each group, `WebFetch` the common `authoritative_source` once and hold the result in memory for the run. When processing a member event, use the cached content instead of re-fetching.

### 5. Per-event research

For each event whose `current.status` is `searching` or `found` (skip `on_calendar` and `skipped`):

1. **Search.** Run `WebSearch` with each of `search_hints`, concatenated with the target year. Collect the top promising results.
2. **Fetch.** If the event is in a pre-fetched `research_group`, use the cached content. Otherwise `WebFetch` the `authoritative_source` if set.
3. **Extract**, branching on `source_type`:
   - **`free_text`** — reason over the fetched content and search snippets. Identify start and end dates. If the event is naturally multi-day contiguous, produce a single `{start, end}` occurrence. If it's multi-occurrence within a year, produce one entry per distinct date range.
   - **`regulatory_table`** — locate the row/section matching this specific event (e.g. the Marine Area number in the `id` or `name`). Extract each distinct open date. Produce one `{start, end}` per open day (start == end for single-day opens).
4. **Assess confidence:**
   - `high` — dates appear on the authoritative source itself, or in multiple independent reputable sources, and are unambiguous.
   - `medium` — dates appear in secondary sources only, or authoritative source has dates but phrased ambiguously.
   - `low` — conflicting or vague information; do not record dates, leave `occurrences: []`.
5. **Record.** Update the event's `current` block:
   - `occurrences`: the extracted list
   - `source_url`: the URL you pulled dates from
   - `confidence`: as above
   - `last_checked`: today's date
   - `status`: `searching` if you found nothing, `found` if you extracted dates at medium confidence, stays `searching` and write `found` only when you're about to commit to the calendar (see step 6)

### 6. Sync to calendar

Only for events at `high` confidence.

**6a. Reconcile orphaned state.** Before creating any new calendar entries, check whether entries for this event's occurrences already exist on the user's calendar but got disconnected from the YAML (typical cause: a hand-edit reset `calendar_event_ids: []`, or a prior run crashed after the create but before the YAML write).

For each index `N` in `current.occurrences` where `calendar_event_ids[N]` is empty:

1. Call `mcp__claude_ai_Google_Calendar__list_events` on the user's primary calendar for a window covering `occurrence.start` through `occurrence.end + 1 day`.
2. Look for entries where ALL of:
   - `summary` starts with `[Tentative]` (or `[Estimated]` if reconciling an estimate-event placeholder)
   - `description` contains the event's `source_url` OR the signature line `Auto-added by the fun-calendar skill`
   - `start.date` equals `occurrence.start`
3. If **exactly one** match: re-link — store the existing calendar id in `calendar_event_ids[N]` and skip the create for this slot. Do not modify the entry.
4. If **zero** matches: fall through to 6b and create normally.
5. If **multiple** matches: report as ambiguous in the run summary, leave `calendar_event_ids[N]` empty, skip the create, and let the user investigate. Do not guess.

**6b. Create / update / delete.** For each index `N` in `current.occurrences`:

- If `calendar_event_ids[N]` is still empty (no reconciliation match): call `mcp__claude_ai_Google_Calendar__create_event` on the user's primary calendar with:
  - `summary`: `[Tentative] <Name>` — include the year if the event name doesn't already reference it.
  - All-day event (`start.date` and `end.date`; Google Calendar all-day end is exclusive, so `end.date = occurrence.end + 1 day`).
  - `description`: the `source_url`, the date auto-added, and the line `Auto-added by the fun-calendar skill — please confirm the date and strip the [Tentative] prefix once verified.` (This exact signature is what step 6a matches on; do not remove or reword it.)
  - Store the returned event id in `calendar_event_ids[N]`.
- If `calendar_event_ids[N]` is set but the stored dates differ from the occurrence: call `update_event` to correct the entry. Do not create a second calendar entry.
- If a previously-stored occurrence has disappeared from the new extraction (rare — e.g. WDFW cancelled an open day): call `delete_event` and remove the id and occurrence.

After syncing, set `status: on_calendar` if every occurrence has a calendar id; otherwise `found`.

### 7. Persist

Write `events.yaml` back with the updated `current` blocks. Preserve the top-of-file comments and overall structure; only the mutable fields should change.

### 8. Commit (scheduled runs only)

If you are running inside a scheduled remote-agent context (the invoking prompt will typically say so), run:

```
git add events.yaml
git commit -m "check-events: <summary>"
git push
```

Summary line examples: `added burning-man 2026 dates`, `no changes`, `found bumbershoot (medium confidence, not yet on calendar)`, `synced 3 shrimp open days for area 8-1`.

If running interactively (user invoked `/check-events` locally), don't auto-commit — leave the YAML modified and let the user commit.

### 9. Report

Print a concise summary to the user:
- Events checked
- Events with new occurrences added to calendar
- Events still searching
- Any events where extraction failed or was low-confidence (so the user can investigate)

## Edge cases

- **Duplicate prevention.** Never create a calendar entry when `calendar_event_ids[N]` is already non-empty. Trust the stored id. For empty slots with matching pre-existing calendar entries, reconcile per 6a rather than creating duplicates.
- **Ambiguous natural language** ("late August"). Don't guess a specific date. Leave `occurrences: []`, status `searching`, and note the ambiguity — that's what `/estimate-event` is for.
- **Source-type mismatch.** If `regulatory_table` extraction fails to locate the expected row (e.g. WDFW restructured the page), fall back to treating the content as `free_text`, but cap confidence at `medium` — don't silently drop the event.
- **Calendar API failure.** If `create_event` fails for one occurrence, continue with the others; record the successful ids. Leave the failed slot empty and the status at `found` (not `on_calendar`) so the next run retries.
- **Date corrections mid-season.** If updated dates arrive (e.g. WDFW revises an open day), prefer `update_event` on the existing id over delete + create, so any notes the user added to the calendar entry survive.

## Output formatting

Keep the report terse — one line per event with status, occurrences, and action taken. Don't dump research transcripts; the `source_url` in the YAML is the audit trail.
