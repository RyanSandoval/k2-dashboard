# Priorities Schema

**Version:** 1.0  
**File:** `k2-data/priorities.json` (private repo only)  
**Writer:** K2 agent  
**Reader:** k2-dashboard browser client

## Overview

The priorities file defines Ryan's current focus across all active projects. K2 ranks items by importance and urgency, then presents the top 3 prominently and organizes the rest by Eisenhower quadrant (Do / Schedule / Delegate / Drop).

## Schema

```json
{
  "schemaVersion": 1,
  "asOf": "2026-12-05",
  "updatedAt": "2026-12-05T10:30:00Z",
  "top3": ["A1", "B2", "C1"],
  "items": [
    {
      "code": "A1",
      "title": "Review quarterly metrics deck",
      "project": "metrics-review",
      "quadrant": "do",
      "rank": 1,
      "nextStep": "Review slides 1-15",
      "when": "2026-12-05",
      "reason": "Board meeting tomorrow",
      "status": "open"
    }
  ],
  "done": []
}
```

## Field Definitions

### Root Object

- **schemaVersion** `number` — Schema version (currently `1`)
- **asOf** `string` — ISO date when this priority list was current (e.g. `"2026-12-05"`)
- **updatedAt** `string` — ISO 8601 timestamp of last update
- **top3** `string[]` — Array of up to 3 item codes representing highest-priority items
- **items** `object[]` — Array of active priority items
- **done** `object[]` — Array of completed items from this week (optional, for display only)

### Item Object

Each item in the `items` array contains:

- **code** `string` — Stable, unique identifier (e.g. `"J1"`, `"S2"`)
  - Format: `[A-Z][0-9]+` (project letter + number)
  - Never reused, even after completion
- **title** `string` — Brief description of the task or milestone
- **project** `string` — Project identifier or name (e.g. `"job-search"`, `"website-redesign"`)
- **quadrant** `string` — Eisenhower matrix quadrant
  - Values: `"do"` | `"schedule"` | `"delegate"` | `"drop"`
- **rank** `number` — Sort order within all items (lower = higher priority)
- **nextStep** `string` — Specific next action to take
- **when** `string` — ISO date for when this should be done or reviewed
- **reason** `string` — Brief explanation of why this is prioritized
- **status** `string` — Current state
  - Values: `"open"` | `"blocked"` | `"done"` | `"dropped"`

### Done Object

Completed items in the `done` array use a simplified structure:

- **code** `string` — Item code
- **title** `string` — Task description
- **doneAt** `string` — ISO 8601 completion timestamp

## Example with Multiple Items

```json
{
  "schemaVersion": 1,
  "asOf": "2026-12-05",
  "updatedAt": "2026-12-05T14:22:00Z",
  "top3": ["W1", "P2", "D1"],
  "items": [
    {
      "code": "W1",
      "title": "Deploy homepage redesign",
      "project": "website",
      "quadrant": "do",
      "rank": 1,
      "nextStep": "Review final mockups with team",
      "when": "2026-12-05",
      "reason": "Launch scheduled for Monday",
      "status": "open"
    },
    {
      "code": "P2",
      "title": "Q4 budget review",
      "project": "planning",
      "quadrant": "schedule",
      "rank": 2,
      "nextStep": "Schedule meeting with finance",
      "when": "2026-12-08",
      "reason": "Due end of week",
      "status": "open"
    },
    {
      "code": "D1",
      "title": "Update team calendar",
      "project": "admin",
      "quadrant": "delegate",
      "rank": 3,
      "nextStep": "Assign to assistant",
      "when": "2026-12-06",
      "reason": "Low priority, can be delegated",
      "status": "open"
    }
  ],
  "done": [
    {
      "code": "W3",
      "title": "Review accessibility audit",
      "doneAt": "2026-12-04T16:30:00Z"
    }
  ]
}
```

## Graceful Degradation

The dashboard handles missing or malformed data gracefully:

- If `priorities.json` does not exist, the priorities card is not shown
- If the file exists but is malformed JSON, an error is logged and the card shows an empty state
- Missing optional fields are handled with sensible defaults
- Future schema versions will be backward-compatible or include migration logic

## Notes

- This file is **never** written by the browser — only K2 may update it
- Item codes are project-scoped to avoid conflicts
- The `top3` array may contain fewer than 3 items
- Items in the `done` array are pruned by K2 weekly
- All dates use ISO 8601 format for consistency and parseability
