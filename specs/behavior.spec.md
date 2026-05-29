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
- Closing the main window **does not stop a running timer and does not quit the app** — the tray icon and timers stay alive. The session keeps running until explicitly stopped or the user quits the app via the OS application menu. (Quit behavior: see below.)
- On force-quit / crash: the active session row remains in the DB with `ended_at = null`. On next launch, the app shows that session as still running, with elapsed time computed from `started_at` to `now`. The user can choose to keep timing or stop it; either way, no time is silently lost.
- On graceful quit (`Cmd+Q` / `Alt+F4` / explicit Quit menu): the running session is stopped first, then the app exits.

---

## Tray icon

The app maintains an icon in the OS notification area: macOS menu bar, Windows system tray, Linux system tray (where the desktop environment supports it).

- Single-click the icon to open (or focus, if already open) the main window.
- v1 keeps the icon **minimal** — clicking opens the window; there is no quick-actions menu. The tray icon exists primarily so the app's continued running is visible and so the user has a way back to the window after closing it.
- Closing the main window hides it; the tray icon and any running session continue. Reopening from the tray restores the window with the same state.
- Quit happens only via the OS application menu's Quit item, `Cmd+Q` (macOS), or `Alt+F4` (Windows / Linux).

---

## Check-in prompt

At a configurable interval (default **30 minutes**), the app surfaces an always-on-top window prompting the user to confirm or update what they are working on.

- The window appears on top of other apps and across desktop spaces, visually loud and hard to miss. **The operating system prevents apps from stealing keyboard focus from the user's active app** — the prompt is highly visible, but the user must click it to interact. This is a hard OS limit, not a v1 simplification.
- The prompt is enabled by default. It can be turned off entirely in Preferences.

Contents of the prompt:

- **If a session is currently running** — "Still working on **<task>**?" with the elapsed session time.
  - **Yes** — dismiss; the timer keeps running.
  - **Switch task** — opens the task picker / new-task input. Starting a different task auto-stops the prior session (standard rule).
  - **Stop** — ends the active session.
- **If no session is currently running** — "What are you working on?"
  - A free-text input that creates and starts a task (or picks an existing one from a suggestion list).
  - **Not right now** — dismiss without starting anything.

All variants offer **Snooze**: 15 minutes, 30 minutes, 1 hour, or **Off for today** (suppress until next local midnight). The user's default-snooze preference (set in Preferences) is the preselected button.

Scheduling rules:

- The prompt schedule resets after every prompt interaction — the next prompt fires N minutes from then, not from app launch or from the previous tick.
- Snooze state is persisted, so quitting and relaunching the app does not bypass an active snooze.
- Closing the prompt via the OS close button (red X / X) counts as "dismiss without snooze" — the schedule resets and the next prompt fires after a full interval.

---

## Autostart on login

The app can be configured to start automatically when the user logs in to their computer.

- Default is **off** — the user opts in via Preferences.
- When enabled, the app starts **minimized to the tray** (no main window opens on login). Any unresolved active session (`ended_at IS NULL`) resumes normally per Persistence, and the check-in scheduler runs from the moment of launch.
- Toggling the setting takes effect immediately and writes / removes the OS-specific autostart artifact:
  - macOS: a Login Item registered via `SMAppService` (macOS 13+).
  - Windows: a `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` registry entry.
  - Linux: a `.desktop` file under `~/.config/autostart/`.
- If the OS artifact is removed externally (e.g. the user disables the login item in System Settings), the next time Preferences is opened it reflects the OS-reported state.

---

## Preferences

A small Preferences window, opened from the OS application menu (macOS app menu → Preferences; Windows / Linux: File → Preferences).

Settings exposed in v1:

- **Autostart on login** — on / off.
- **Check-in prompts** — on / off.
- **Prompt interval** — integer minutes (default 30, valid range 5–240).
- **Default snooze** — 15 / 30 / 60 minutes (controls which snooze button is preselected on the prompt).

Behavior:

- Changes take effect immediately — there is no Apply button.
- Preferences is non-modal; the main window and the check-in prompt can appear alongside it.
- Settings are persisted in the same SQLite DB as tasks (see coding spec § Data model).

---

## Out of scope for v1

- Cloud sync / multi-device
- Team / sharing features
- Invoicing, billing, or hourly-rate calculations
- Tags, projects above tasks, or any hierarchy
- Calendar / chart visualizations beyond the daily and all-time totals on each row
- Idle detection, auto-pause (the check-in prompt covers the "are you actually working?" case for v1)
- OS notification banners — the check-in prompt uses an always-on-top window, not the system notification center
- A quick-actions tray menu (start/stop most-recent from the tray) — v1 ships a minimal tray icon only
- Import / export (other than the raw SQLite file on disk)

---

## Future ideas (not in v1)

- Always-on-top floating mini-timer window
- Idle detection — auto-pause after N minutes of no input, with a "you were idle, drop the time?" prompt on return
- Tags or a single-level "project" parent above tasks
- Daily / weekly summary view (calendar heatmap or bar chart)
- CSV / JSON export
- Global keyboard shortcuts for start / stop / switch
- Quick-actions tray menu (active task name, start/stop most-recent from the tray icon) — v1 ships a minimal tray icon; the menu is a future enhancement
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
