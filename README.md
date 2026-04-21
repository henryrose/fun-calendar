# fun-calendar

Automated tracker that watches a curated list of recurring recreational events, finds newly-published dates, and drops tentative entries onto the primary Google Calendar.

## Why

Annual events (festivals, shellfish openers, community happenings) keep getting missed because the dates aren't on the calendar early enough. This repo runs a weekly job that does the watching.

## How it works

- **Watchlist** — `events.yaml` at the repo root. Hand-editable, git-tracked. Each entry describes one event and carries its history + current state.
- **Skills** — Claude Code skills in `.claude/skills/` do the actual work. They're invoked either manually (e.g. `/check-events`) or by a scheduled remote agent.
- **Scheduling** — a weekly remote trigger created via `/schedule` invokes `/check-events`. Runs in the cloud; no laptop dependency. Commits YAML changes back to this repo.
- **Calendar** — entries land on the primary Google Calendar prefixed with `[Tentative]` (from `/check-events`) or `[Estimated]` (from `/estimate-event`). Both are safe to delete or rename once you verify.

## Skills

| Command            | Purpose                                                                    |
| ------------------ | -------------------------------------------------------------------------- |
| `/check-events`    | Main loop: search for any missing dates, add tentative calendar entries.   |
| `/add-event`       | Append a new event to the watchlist (interactive).                         |
| `/events-status`   | Summarize the watchlist: what's on the calendar, what's still pending.     |
| `/estimate-event`  | Predict a date for an event from its history; optionally add a placeholder.|

Skill source is in `.claude/skills/<name>/SKILL.md`.

## `events.yaml` schema

```yaml
events:
  - id:                  # slug, stable key, used for dedupe
    name:                # display name used on calendar entries
    category:            # freeform label
    typical_window:      # plain-English timing hint
    source_type:         # free_text | regulatory_table
    search_hints:        # list of WebSearch queries (year-agnostic form preferred)
    authoritative_source: # canonical URL to WebFetch
    research_group:      # optional shared-fetch key; events sharing this string are fetched once per run
    notes:               # freeform reminder
    history:             # list of prior years, each {year, occurrences: [{start, end}, ...]}
    current:             # mutable block, rewritten by /check-events
      year:
      occurrences:       # list of {start, end} (start == end for single-day)
      status:            # searching | found | on_calendar | skipped
      source_url:
      confidence:        # high | medium | low
      last_checked:
      calendar_event_ids: # parallel to occurrences, one id per entry
```

### Status values

| Status        | Meaning                                                                   |
| ------------- | ------------------------------------------------------------------------- |
| `searching`   | No dates found yet. Will be re-checked on every run.                      |
| `found`       | Dates extracted at medium confidence. Not on the calendar yet.            |
| `on_calendar` | Every occurrence has a calendar entry. Will only be re-checked for drift. |
| `skipped`     | Manually paused. Skipped by `/check-events`.                              |

### `source_type`

- `free_text` — prose sites (most festival pages). Extraction is LLM reasoning over the content.
- `regulatory_table` — structured table keyed by region/area (WDFW shrimp seasons, similar). Extraction pulls specific rows.

### `research_group`

Optional. If several events share the same `authoritative_source` (e.g. all WDFW shrimp Marine Areas on one page), give them the same `research_group` string. `/check-events` will `WebFetch` the page once per run and reuse the content across group members.

## Setup

1. **Seed the watchlist.** Edit `events.yaml` to reflect the events you actually care about. The committed file has Burning Man, Bumbershoot, and WDFW Shrimp Area 8-1 as examples that exercise the main schema shapes — replace or extend as you like. `/add-event` handles one-off additions cleanly.
2. **Test `/check-events` manually.** Run `/check-events` from this repo. Confirm it updates `events.yaml` and creates calendar entries for anything it finds with high confidence.
3. **Wire the schedule.** Invoke `/schedule` and set up a weekly cron (Monday mornings is a good default) whose prompt is something like:

   > `cd /Users/henry.rose/workspace/fun-calendar && run the check-events skill. Commit and push any changes to events.yaml.`

4. **Let it run.** Check back on Mondays. Use `/events-status` to see what's pending; use `/estimate-event <id>` when you want a placeholder ahead of official dates being published.

## When does something need manual attention?

- An event has sat in `searching` for weeks despite the organizer obviously publishing dates somewhere — the `search_hints` probably need updating, or the `authoritative_source` URL has drifted.
- A calendar entry has wrong dates — fix it in `events.yaml` (`current.occurrences`), then let `/check-events` reconcile via `update_event` on its next run. Or simply delete the calendar entry and clear `calendar_event_ids[N]` so the next run recreates it.
- `/events-status` flags a stale `last_checked` — the scheduled trigger may have stopped running. Check `/schedule`.
