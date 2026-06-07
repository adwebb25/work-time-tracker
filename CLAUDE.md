# Work Time Tracker

A single-file personal productivity app for tracking daily work hours against a 40-hour weekly goal. Runs entirely in the browser — no server, no dependencies to install, no account.

## File

| File | Purpose |
|------|---------|
| `index.html` | The entire app — HTML, CSS, and JS in one file |

## How to Open

Double-click `index.html` or run:
```
open index.html
```

## Features

### Timer
- **Start / Break / Stop** buttons
- Break time is tracked separately and subtracted from total worked time
- Active session survives browser close/refresh (persisted in `localStorage` under key `wt_active_v2`)
- Sessions under 30 seconds are discarded

### Stats Cards
- Today, This Week, This Month, This Year — all update live

### Weekly Goal
- 40-hour goal with a live progress bar
- Shows hours remaining / "Goal reached!" when complete

### Charts (Chart.js 4.4, loaded from CDN)
- **Week** — bar chart Mon–Sun, 8h/day goal line, prev/next navigation
- **Month** — bar chart per day of month
- **Year** — bar chart per month (goal line scales by weeks in month)
- **All Time** — line chart of weekly totals across full history

### Session Log
- Shows last 100 sessions, newest first
- Columns: Date, Start, End, Worked, Break
- Delete individual sessions
- **Export CSV** downloads all sessions as `work-sessions-YYYY-MM-DD.csv`
- **Clear All** deletes everything (with confirmation)

## Data Storage

All data lives in the browser's `localStorage`:

| Key | Contents |
|-----|----------|
| `wt_sessions_v2` | JSON array of completed sessions |
| `wt_active_v2` | In-progress session (cleared on Stop) |

### Session Object Shape
```json
{
  "id": "lp3x2abc9f",
  "date": "2026-05-01",
  "startTime": 1746100000000,
  "endTime":   1746107200000,
  "workedMs":  7140000,
  "breakMs":   60000
}
```

## Tech Stack

- Vanilla HTML/CSS/JS — no framework, no build step
- [Chart.js 4.4](https://www.chartjs.org/) via CDN for graphs
- `localStorage` for persistence
- Dark theme using CSS custom properties

## Constants (easy to change)

Located near the top of the `<script>` block in `index.html`:

```js
const GOAL_MS = 40 * 3600000; // weekly hour goal (currently 40h)
```

The week starts on **Monday** (`weekStart()` function, line ~215 in the script).
