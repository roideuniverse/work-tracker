# work-tracker — App Behavior Spec

work-tracker is a personal desktop time tracker. The user creates named tasks, starts a timer when they begin working on one, stops it when they switch or finish, and looks back to see how their time was spent.

### Target users

- A single user (the developer) tracking their own work
- Nobody else — the app is local-first, single-user, no accounts, no sync, no sharing

### Platforms

- macOS, Windows, Linux (Compose Multiplatform Desktop)
- iOS, Android, and a web/Chrome viewer are explicitly **deferred** until after the desktop app is solid. They are listed under Future ideas. The KMP source-set layout exists to keep that path open without paying for it now.

---

## Tasks

A **task** is a named thing the user works on (e.g. "work-tracker", "client X review", "deep reading").

- The user can create a task by entering a name and submitting it from the main screen.
- Task names are free text. Duplicates are allowed (the user is in charge); they're distinguished by id internally.
- Tasks can be renamed and deleted. Deleting a task also deletes its sessions (see Persistence).
- There is no project / folder hierarchy in v1 — the task list is flat.

---

## Sessions

A **session** is one continuous run of a timer for one task. It has a start time, optionally an end time (`null` while running), and belongs to exactly one task.

- At any moment, **at most one session is running across the whole app**. Starting a new task auto-stops whichever task was running.
- Starting a task creates a new session row immediately with `ended_at = null`. Stopping fills in `ended_at = now`.
- A session whose `ended_at` is `null` is "the active session". On launch, if such a row exists, the app resumes timing it — the user did not lose that time.
- A session must have a non-zero duration when stopped: if the user starts and stops within ~1 second, the session is discarded rather than recorded as a near-zero entry.

---

## Main view

The main window shows:

- An **input field** at the top for adding a new task (`+ New task`). Pressing Enter creates it and clears the input.
- A **task list** below the input. Each row shows:
  - Task name
  - Today's total time on this task (e.g. `1h 23m`)
  - All-time total time on this task
  - A **Start / Stop button** on the right
- The currently running task (if any) is visually distinguished (highlighted row) and its today/all-time totals tick upward in real time as the session runs.
- A small **status bar** at the bottom shows: total tracked time today across all tasks, and the active task name + elapsed session time if a session is running.

Display rules:

- Times are formatted as `Xh Ym` for ≥ 1 minute, `Ym Zs` for under an hour, `Zs` for under a minute.
- "Today" is calendar-local: rolls over at local midnight.
- The list is sorted with the active task first, then by most recently used.

---

## Start / stop

- Clicking **Start** on a task starts a session for it. If another task was running, that session is stopped (its `ended_at` set to `now`) before the new one starts. The transition is atomic from the user's perspective — they never see two running tasks.
- Clicking **Stop** on the active task ends its session.
- Keyboard: a global shortcut to start/stop the most-recently-used task is a future feature, not v1.

---

## Editing tasks

- Right-click (or a `⋯` menu) on a task row offers: **Rename**, **Delete**.
- Rename opens an inline editor on the row.
- Delete asks for confirmation if the task has any sessions; if confirmed, both the task and its sessions are removed. Deletion is permanent — there is no undo in v1.

---

## Persistence

- All state is persisted to a local SQLite database in the OS-appropriate user data dir (e.g. `~/Library/Application Support/com.roideuniverse.worktracker/work-tracker.db` on macOS).
- Closing the window **does not stop a running timer** — the session keeps running until explicitly stopped or the user quits the app. (Quit behavior: see below.)
- On force-quit / crash: the active session row remains in the DB with `ended_at = null`. On next launch, the app shows that session as still running, with elapsed time computed from `started_at` to `now`. The user can choose to keep timing or stop it; either way, no time is silently lost.
- On graceful quit (`Cmd+Q` / window close + explicit Quit menu): the running session is stopped first, then the app exits.

---

## Out of scope for v1

- Cloud sync / multi-device
- Team / sharing features
- Invoicing, billing, or hourly-rate calculations
- Tags, projects above tasks, or any hierarchy
- Calendar / chart visualizations beyond the daily and all-time totals on each row
- Reminders, notifications, idle detection, auto-pause
- Import / export (other than the raw SQLite file on disk)

---

## Future ideas (not in v1)

- Always-on-top floating mini-timer window
- Idle detection — auto-pause after N minutes of no input, with a "you were idle, drop the time?" prompt on return
- Tags or a single-level "project" parent above tasks
- Daily / weekly summary view (calendar heatmap or bar chart)
- CSV / JSON export
- Global keyboard shortcuts for start / stop / switch
- System tray icon with quick start/stop
- **Android viewer** — read-only companion app (Compose Multiplatform Android target) that displays the user's tasks and totals from the cloud-synced state
- **iOS viewer** — same as Android, on iOS (Compose Multiplatform iOS target)
- **Web / Chrome extension viewer** — small browser-based viewer of the synced state
- **Cloud sync via CRDT** — replicate state across desktop and the viewer apps using Atoms Lithium (`atoms-co/lithium-crdt`) over a cheap cloud DB (Turso / Cloudflare D1 / Supabase — TBD). Single-user; auth via a shared bearer token paste-in to start.

---

## Non-functional behavior

- The app starts and is interactive within a second or two on a modern machine.
- Start / stop feels instant — the row's button state and totals update on the next frame.
- Recorded time is durable: the app must never silently lose a session. A crash mid-session is recoverable to "the session is still running" on next launch.
- The DB is small. The app is single-user and most users will accumulate kilobytes per day, megabytes per year.
