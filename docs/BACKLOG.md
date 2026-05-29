# work-tracker Backlog

Lightweight tracker for things noted but not scheduled. Each entry: a one-line title,
the context that motivated it, and rough size. Promote items into GitHub issues when
they're ready to work on (drafts can live in `docs/issue-drafts/` first).

Conventions:
- **Size:** S (under an hour), M (afternoon), L (multi-session), XL (cross-cutting)
- **Tags** in italics — module, area, or theme

---

## Bugs

_(none yet — app is still the starter scaffold)_

---

## Enhancements

- **Wire up SQLDelight** — add the `app.cash.sqldelight` plugin to the Gradle build,
  add the `sqlite-driver` dependency to `jvmMain`, configure the database name and
  package, and add the schema/queries described in `specs/coding.spec.md` under
  `composeApp/src/commonMain/sqldelight/com/roideuniverse/worktracker/db/`. First
  end-to-end milestone toward the MVP.
  *Size:* M *Tags:* gradle, database, sqldelight

- **`TaskRepository` interface + JVM impl** — defined in
  `specs/coding.spec.md`; needs to be coded. Includes `observeTasks`,
  `observeActiveSession`, `createTask`, `renameTask`, `deleteTask`, `startSession`,
  `stopActiveSession`. Written behind unit tests against in-memory SQLite as the spec
  prescribes.
  *Size:* M *Tags:* domain, database, tests

- **App data dir resolution** — small JVM helper that returns the per-OS data dir
  (`~/Library/Application Support/...` on macOS, `XDG_DATA_HOME` on Linux,
  `%LOCALAPPDATA%` on Windows) and ensures it exists. Used to locate the SQLite
  file. Trivial but spec-required and worth its own task so the platforms get
  tested individually.
  *Size:* S *Tags:* jvm, platform

- **Replace starter UI with the main view** — task list with start/stop button per
  row, today/all-time totals, status bar, "+ New task" input. Spec is in
  `specs/behavior.spec.md` § Main view. Done = the starter "Click me!" Compose is
  gone and the real screen is in.
  *Size:* M *Tags:* ui, compose

- **Live elapsed-time tick on the active row** — `LaunchedEffect` with `delay(1.seconds)`
  reading `Clock.System.now()` against the active session's `startedAt`. Pure UI
  math, no DB polling. Defined in `specs/coding.spec.md` § Concurrency.
  *Size:* S *Tags:* ui, compose

- **Crash-recovery resume on launch** — when the app starts and finds a session row
  with `ended_at IS NULL`, it must surface as the active session in the UI. The
  repository tests should cover this directly (spec lists it under Testing).
  *Size:* S *Tags:* repository, durability, tests

- **Graceful quit hook stops active session** — wiring through Compose Desktop's
  application lifecycle so `Cmd+Q` / explicit Quit closes the active session row
  before exiting. Force-quit / SIGKILL is unaffected (the app's recovery path
  handles that).
  *Size:* S *Tags:* app, desktop-lifecycle

- **Task rename / delete UX** — right-click or `⋯` row menu with Rename (inline
  editor) and Delete (confirmation when sessions exist). `ON DELETE CASCADE`
  handles the underlying data; the surface is purely UI.
  *Size:* M *Tags:* ui, compose

- **Adopt a Gradle version catalog entry for SQLDelight** — once the DB is wired up,
  move version literals into `gradle/libs.versions.toml` so plugin and runtime
  versions stay aligned. The catalog already exists for Compose deps.
  *Size:* S *Tags:* gradle, dx

- **CI on pull requests** — once a git remote is set up, a minimal GitHub Actions
  workflow that runs `:composeApp:jvmTest` on every PR catches regressions in the
  repository contract without needing a UI runner.
  *Size:* S *Tags:* ci, dx

- **`setting` table + `SettingsRepository`** — extend the SQLDelight schema with the
  key-value `setting` table from `specs/coding.spec.md` § Data model. Implement
  `SettingsRepository` (commonMain interface + JVM impl) with defaults written on
  first run. Repository tests cover round-trip of each setter and `snoozePromptsUntil`.
  *Size:* M *Tags:* database, settings, tests

- **Tray icon (minimal)** — add a tray icon declared in `application { }`. Single
  click opens or focuses the main window; if closed, recreate it. Move main-window
  lifetime out of `exitApplication()` — closing it hides only. Quit happens via
  Quit menu / `Cmd+Q` / `Alt+F4`.
  *Size:* S *Tags:* ui, desktop-lifecycle, tray

- **Check-in prompt window** — Compose `Window(alwaysOnTop = true)` rendering the
  two variants (active session vs no session) per `specs/behavior.spec.md` § Check-in
  prompt. Includes the snooze buttons (15m / 30m / 1h / Off for today) with the
  user's default-snooze preselected.
  *Size:* M *Tags:* ui, compose, prompt

- **Prompt scheduler coroutine** — long-lived coroutine in `Main.kt` that watches
  `Settings.promptsEnabled`, `promptIntervalMinutes`, and `observeSnoozedUntil()`
  and opens the prompt window at the right time. Next-fire derivation per
  `specs/coding.spec.md` § Check-in prompt scheduler. Tested under `TestScope` /
  virtual clock.
  *Size:* M *Tags:* scheduler, coroutines, tests

- **macOS: prompt follows desktop spaces** — set
  `NSWindow.collectionBehavior |= [.canJoinAllSpaces, .fullScreenAuxiliary]` on the
  prompt window via JNA + Foundation so the prompt appears wherever the user is.
  macOS-only; safely no-op elsewhere.
  *Size:* S *Tags:* macos, jna, prompt

- **`AutostartManager` (macOS)** — `SMAppService.mainAppService` register / unregister.
  Disable the Preferences toggle on macOS 12 or earlier with a tooltip explaining
  the OS-version requirement.
  *Size:* S *Tags:* macos, autostart

- **`AutostartManager` (Windows)** — write / remove `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\WorkTracker`
  via `reg.exe` shell-out. Avoid pulling in a native registry-access dependency.
  *Size:* S *Tags:* windows, autostart

- **`AutostartManager` (Linux)** — write / remove
  `~/.config/autostart/com.roideuniverse.worktracker.desktop`. Generate the
  `.desktop` content from a template at install time.
  *Size:* S *Tags:* linux, autostart

- **Preferences window** — second Compose `Window` opened from the OS application
  menu (`Preferences…`). Four settings per spec: autostart, prompts on/off,
  prompt interval, default snooze. Non-modal, live-updating, no Apply button.
  *Size:* M *Tags:* ui, compose, settings

---

## Features

- **Always-on-top floating mini-timer window** — small secondary window showing the
  active task name + elapsed time, pinned above other apps. Compose Multiplatform
  Desktop supports `alwaysOnTop = true` on `Window`. Out of v1 scope per
  `specs/behavior.spec.md` § Future ideas.
  *Size:* M *Tags:* ui, desktop, future

- **Idle detection with auto-pause prompt** — after N minutes of no keyboard or mouse
  activity, the active session is marked "possibly idle"; on next user interaction
  the app asks whether to drop the idle time. Requires a JVM input-monitor (e.g.
  `JNativeHook`) which is a non-trivial dependency.
  *Size:* L *Tags:* desktop, durability, future

- **Tags or single-level project parent** — group related tasks (e.g. "client X")
  for filtering and aggregate totals. Adds a `tag` table or a `project_id` column
  to `task`. Decide between flat tags (many-to-many) and single-parent (one-to-many)
  before designing.
  *Size:* M *Tags:* schema, ui, future

- **Daily / weekly summary view** — a separate screen showing a calendar heatmap
  or per-day stacked bar chart of time per task. Read-only view over the existing
  schema.
  *Size:* L *Tags:* ui, viz, future

- **CSV / JSON export** — write all sessions (or a date range) to a chosen file.
  Compose Multiplatform's file dialog wrappers cover the picker.
  *Size:* S *Tags:* export, future

- **Global keyboard shortcuts** — start / stop / toggle most-recent task without
  the window being focused. Requires native key-hook on each OS; non-trivial.
  *Size:* L *Tags:* desktop, future

- **Quick-actions tray menu** — extend the v1 minimal tray icon with a quick menu:
  active task name + elapsed, Start / Stop most-recent, Pause prompts for 30 min,
  Open window, Quit. v1 ships only the click-to-open icon; the menu is the next
  enhancement on the tray surface.
  *Size:* M *Tags:* desktop, tray, future

- **Cloud sync via Atoms Lithium CRDT** — once the desktop app is solid, lift the
  source-of-truth from local SQLite into a Lithium-managed CRDT replicated through a
  cheap cloud DB. Lithium (`atoms-co/lithium-crdt`, Apache-2.0, JVM + Android only)
  uses protobuf field-level LWW + counter merging with a parallel `VersionNode` tree
  per record. Implications: data model migrates to protobuf, local SQLite becomes a
  materialized view rebuilt from CRDT state, repository signatures are unchanged
  (hence the early UUID PK choice — see `specs/coding.spec.md` § Why UUID primary
  keys). iOS / web don't link Lithium and stay read-only off the cloud DB.
  *Size:* XL *Tags:* multiplatform, sync, crdt, future

- **Pick the cloud DB** — candidates: Turso (libSQL, generous free), Cloudflare D1
  (SQLite at the edge, ~free), Supabase (Postgres + free auth tier), Backblaze B2 /
  Cloudflare R2 (object storage if we keep it dumb-blob). Decision blocks the sync
  work above. State-based protobuf + per-record version metadata fits any of them;
  pick on cost, latency from likely client locations, and auth ergonomics.
  *Size:* M *Tags:* sync, infra, future

- **Single-user shared-secret auth for cloud sync** — cheapest workable identity
  layer for the cloud sync. One bearer token generated per user, pasted into each
  client at setup, stored in the platform secret store (Keychain / Credential
  Manager / libsecret). No login flow, no provider dependency. Upgrade path to a
  free-tier auth provider (Supabase / Clerk) if the shared-secret friction becomes
  real.
  *Size:* M *Tags:* sync, auth, future

- **Android viewer app** — read-only companion that surfaces tasks + totals from
  the cloud-synced state. Adds the Android target to the KMP project, includes the
  same `TaskRepository` interface, swaps the JVM `JdbcSqliteDriver` for the
  SQLDelight `AndroidSqliteDriver`. UI reuses commonMain Compose. Lithium has an
  Android implementation (Wire) so this client can also write if we lift the
  read-only constraint later.
  *Size:* L *Tags:* multiplatform, android, sync, future

- **iOS viewer app** — same as Android viewer but on iOS. Compose Multiplatform iOS
  target. Lithium has no iOS support today, so iOS stays read-only against the
  cloud DB. Picks up Xcode / codesigning friction as a tax.
  *Size:* L *Tags:* multiplatform, ios, sync, future

- **Web / Chrome extension viewer** — small browser-based viewer of the synced
  state. Compose Multiplatform's Wasm target is one option; a plain TypeScript
  client is another (zero KMP overhead but separate codebase). Decide based on how
  much UI logic worth sharing with the desktop app. Read-only against the cloud DB.
  *Size:* L *Tags:* web, sync, future

---

## Decided "no" (for context)

- **Exposed for the data layer** — JVM-only. We chose SQLDelight specifically so the
  domain layer stays portable to a future mobile target.
- **A DI framework (Koin / Hilt / Dagger)** — overkill at this scale. Wiring lives in
  `Main.kt`; if it grows past a screenful, a plain `AppContainer` object suffices.
- **Decompose for navigation** — also out of scope until there's more than one screen.
  v1 is a single-window single-screen app.
- **Autoincrement INTEGER primary keys** — chose UUID-as-TEXT instead. Locally either
  works, but autoincrement IDs collide across independent writers, so they would force
  a re-key migration the day we add CRDT sync. UUIDs cost ~30 extra bytes per row,
  which is irrelevant at the data sizes a personal tracker produces.
- **Building the multi-platform / sync layer first** — explicit decision (2026-05-02)
  to ship a working local desktop app before touching cloud DB, CRDT, mobile clients,
  or the Chrome viewer. The KMP source-set layout and UUID PKs preserve the option;
  the rest is parked in the Features section above.
