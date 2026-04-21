---
name: add-event
description: Append a new event to the fun-calendar watchlist in events.yaml. Use when the user says "add an event to the fun calendar", "watch X", "track X", or names a new recurring event they want to be reminded about.
---

# add-event

Interactively collect the fields for a new watchlist entry and append it to `events.yaml`.

## Procedure

### 1. Read the current watchlist

Read `events.yaml`. Note the existing ids and the set of `research_group` values currently in use.

### 2. Collect fields

Ask the user (use `AskUserQuestion` for anything with a short enumerated answer; plain chat is fine for freeform). You need:

- **Name** (required) — the display name. Use AskUserQuestion only if the user didn't provide one in their initial message.
- **Category** — freeform (festival, shellfish, sports, community, etc.). Offer a small menu drawn from categories already used in `events.yaml`, plus "Other".
- **Typical window** — plain-English timing hint (e.g. "Labor Day weekend", "first Saturday in May"). Freeform.
- **Source type** — one of:
  - `free_text` — a site where dates are in prose (most festivals, community events).
  - `regulatory_table` — a site where dates are in a structured table keyed by region/area (WDFW, ferry schedules, etc.).
- **Search hints** — at least one web query string. Prefer year-agnostic forms ("X dates" rather than "X 2026").
- **Authoritative source** — canonical URL, if known.
- **Research group** — only ask if `source_type` is `regulatory_table`. Offer the existing groups in the watchlist plus "None" and "New". If "New", collect a new key name.
- **Notes** — optional freeform reminder.
- **History** — if the user knows prior years' dates, collect them. Otherwise leave `history: []` and let `/check-events` populate over time.

### 3. Generate the id

Slugify the name: lowercase, replace whitespace and punctuation with `-`, strip leading/trailing dashes, collapse repeats.

For regulatory events, prepend a source prefix (e.g. `wdfw-shrimp-area-8-1`) so similar entries sort together. Ask the user to confirm the generated id before proceeding.

### 4. Guard against duplicates

If the generated id already exists in `events.yaml`, stop and report the collision. Offer to suffix a discriminator (e.g. `-north`, `-2`) or to overwrite — require explicit confirmation for overwrite.

### 5. Compose the entry

Build the YAML block using the schema (see README.md or the existing entries in `events.yaml` for reference). The `current` block is always initialized to:

```yaml
current:
  year: <current calendar year>
  occurrences: []
  status: searching
  source_url: null
  confidence: null
  last_checked: null
  calendar_event_ids: []
```

### 6. Append and confirm

Append to the `events:` list in `events.yaml`, preserving formatting and the top-of-file comments. Show the user the final block that was added and the event id, and suggest they run `/check-events` to kick off a search for the current year.

## Edge cases

- **Name collision on slugs.** If two events legitimately share a slug (e.g. two different festivals named "Harvest Fest"), disambiguate by appending location or year-agnostic qualifier, not a number.
- **User gives minimal info.** If the user only provides a name, you can proceed with reasonable defaults (`category: misc`, `source_type: free_text`, `search_hints: ["<name> dates"]`, rest null). Confirm the defaults before writing.
- **User provides a URL but no search hints.** Generate one reasonable hint from the event name and confirm.
