---
description: Predict a watched event's date from its history and optionally add a placeholder calendar entry
---

Read and follow the procedure in `.claude/skills/estimate-event/SKILL.md` — infer a pattern from the given event's `history`, predict a window for the target year, and offer to add a `[Estimated]` placeholder to the primary Google Calendar.

User input (event id or name, and/or target year): $ARGUMENTS
