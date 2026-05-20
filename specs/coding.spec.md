# work-tracker — Coding Spec

### Tech stack

- Kotlin
- Compose Multiplatform for Desktop (Material 3)
- SQLite, accessed through SQLDelight (the SQLite-3.24+ dialect; the JdbcSqliteDriver from `app.cash.sqldelight:sqlite-driver`, which bundles the Xerial SQLite JDBC driver and its native binaries for macOS/Windows/Linux)
- Gradle with Kotlin DSL
- JDK 17+

The project is structured as a Kotlin Multiplatform project with only the JVM (desktop) target enabled. The KMP source-set layout (`commonMain` / `jvmMain`) is preserved so additional targets (Android, iOS) can be added later without restructuring; library choices favor KMP-ready options (this is the main reason the data layer is SQLDelight rather than Exposed, which is JVM-only).

---

## Module structure

The project is a single Gradle module:

- **composeApp** — the entire app. Contains domain models, repository, SQLDelight schema and generated code, JVM entry point, and the Compose UI.

A multi-module split is **not** required at this scale. Splits are introduced only when a real boundary appears — e.g. extracting a `database` module if a second target needs the schema, or extracting a `core-api` module if a plugin system is added.

### Source-set layout (within `composeApp`)

- `src/commonMain/kotlin/com/roideuniverse/worktracker/`
  - `domain/` — pure data classes and interfaces: `Task`, `Session`, `TaskRepository`. No JVM-only types here.
  - `ui/` — Compose screens and composables. Common because Compose Multiplatform is multiplatform-capable.
- `src/jvmMain/kotlin/com/roideuniverse/worktracker/`
  - `Main.kt` — desktop entry point and `Window` shell.
  - `data/` — `TaskRepositoryImpl`, SQLDelight driver wiring, app-data-dir resolution.
- `src/jvmTest/kotlin/com/roideuniverse/worktracker/` — JVM tests (repository tests against in-memory SQLite).
- `src/commonMain/sqldelight/com/roideuniverse/worktracker/db/` — SQLDelight `.sq` files and migration `.sqm` files.

If something needs to know about JVM-specific APIs (file paths, JDBC), it lives in `jvmMain`. Everything else stays in `commonMain` so a future mobile target can reuse it.

---

## Data model

Two tables only. The schema is intentionally small.

```sql
CREATE TABLE task (
  id          TEXT    PRIMARY KEY,    -- UUID v4 string, generated client-side
  name        TEXT    NOT NULL,
  created_at  INTEGER NOT NULL        -- epoch millis
);

CREATE TABLE session (
  id          TEXT    PRIMARY KEY,    -- UUID v4 string, generated client-side
  task_id     TEXT    NOT NULL REFERENCES task(id) ON DELETE CASCADE,
  started_at  INTEGER NOT NULL,
  ended_at    INTEGER                 -- NULL while the session is running
);

CREATE INDEX idx_session_task    ON session(task_id);
CREATE INDEX idx_session_started ON session(started_at);

-- App settings live in the same DB as a tiny key-value table. Keeps schema
-- migrations simple and avoids a separate settings file format.
CREATE TABLE setting (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);
```

Setting keys used in v1: `autostart_enabled` (bool as "0"/"1"), `prompts_enabled` (bool), `prompt_interval_minutes` (int), `default_snooze_minutes` (int), `prompts_snoozed_until` (epoch millis or absent).

**Invariants:**
- At most one row in `session` has `ended_at IS NULL` at any time. Enforced in app code (see Repository), and by a partial unique index for belt-and-suspenders durability:
  ```sql
  CREATE UNIQUE INDEX uq_one_active_session ON session(ended_at) WHERE ended_at IS NULL;
  ```
- `started_at <= ended_at` for finished sessions. App code only ever writes `now` for `ended_at`, so this is true by construction.

### Why UUID primary keys (not autoincrement)

The app is single-writer locally today, so autoincrement INTEGERs would be simpler. UUIDs are chosen anyway because the future direction is multi-device sync via a CRDT layer (see backlog), and autoincrement IDs collide across independent writers — every client would invent its own `id = 1`. Switching primary keys after the fact requires re-keying every row plus every foreign reference and every persisted client cache. UUIDs cost ~30 extra bytes per row (negligible at the data sizes we expect) and keep that future option open without a migration.

### Generating IDs

UUID v4 strings are generated **client-side** at row creation, by the repository — never by the database. In `commonMain`, prefer `kotlin.uuid.Uuid.random().toString()` (Kotlin 2.0.20+ stdlib, KMP-portable). If a JVM-only path needs a UUID before that API is reachable, `java.util.UUID.randomUUID().toString()` is acceptable as a temporary fallback.

---

## Storage

### `TaskRepository` (commonMain)

The single domain contract the UI talks to. All time-tracking operations go through here.

```kotlin
interface TaskRepository {
    fun observeTasks(): Flow<List<TaskWithTotals>>
    fun observeActiveSession(): Flow<ActiveSession?>

    /** Creates a new task and returns its generated UUID. */
    suspend fun createTask(name: String): String
    suspend fun renameTask(id: String, name: String)
    suspend fun deleteTask(id: String)

    /** Starts `taskId`. Stops any currently active session first, atomically. */
    suspend fun startSession(taskId: String)

    /** Stops the active session, if any. No-op when nothing is running. */
    suspend fun stopActiveSession()
}

data class TaskWithTotals(
    val task: Task,
    val totalToday: Duration,
    val totalAllTime: Duration,
    val isActive: Boolean,
)

data class ActiveSession(
    val taskId: String,
    val taskName: String,
    val startedAt: Instant,
)
```

All `id` fields above are UUID v4 strings (see Data model § Generating IDs).

**Semantics:**
- `observeTasks()` is hot. It emits the current task list on subscribe and re-emits whenever the underlying tables change. Totals for the active task are computed including the live session up to `now`; the UI is responsible for ticking the displayed elapsed time at ~1 Hz between emissions.
- `startSession(taskId)` is atomic: if another task is active, its session is closed and the new session opened in a single transaction. The UI never observes two active sessions.
- `stopActiveSession()` discards near-zero sessions (under 1 second; see behavior spec).

### Implementation (jvmMain)

- `TaskRepositoryImpl` wraps the SQLDelight-generated `Database` and dispatches all DB calls to `Dispatchers.IO` before issuing JDBC calls. This is load-bearing: Compose's `rememberCoroutineScope()` is bound to the Main dispatcher and a synchronous `executeAsList()` on Main blocks the next recomposition until it returns.
- The DB file lives at the OS-appropriate user data directory:
  - macOS: `~/Library/Application Support/com.roideuniverse.worktracker/work-tracker.db`
  - Linux: `${XDG_DATA_HOME:-~/.local/share}/com.roideuniverse.worktracker/work-tracker.db`
  - Windows: `%LOCALAPPDATA%\com.roideuniverse.worktracker\work-tracker.db`
- WAL mode is enabled on the SQLite connection (`PRAGMA journal_mode=WAL`) so reads don't block the writer.
- Schema migrations are managed by SQLDelight's `Schema.migrate(driver, oldVersion, newVersion)` mechanism via `.sqm` files alongside the `.sq` source.

### `SettingsRepository` (commonMain)

Settings live in the same SQLite DB as tasks (see Data model). The repository wraps the key-value `setting` table behind a typed surface:

```kotlin
interface SettingsRepository {
    fun observe(): Flow<Settings>

    suspend fun setAutostartEnabled(enabled: Boolean)
    suspend fun setPromptsEnabled(enabled: Boolean)
    suspend fun setPromptIntervalMinutes(minutes: Int)
    suspend fun setDefaultSnoozeMinutes(minutes: Int)

    /** Suppress prompts until the given instant. Pass null to clear an active snooze. */
    suspend fun snoozePromptsUntil(until: Instant?)
    fun observeSnoozedUntil(): Flow<Instant?>
}

data class Settings(
    val autostartEnabled: Boolean,     // default false
    val promptsEnabled: Boolean,        // default true
    val promptIntervalMinutes: Int,     // default 30, valid range 5..240
    val defaultSnoozeMinutes: Int,      // 15, 30, or 60 — default 30
)
```

Defaults are written on first run if absent. Updates take effect immediately for all observers — there is no in-memory cache outside the Flow.

### In-memory variant (testing)

Repository tests use the in-memory SQLite URL `jdbc:sqlite::memory:` via the same `JdbcSqliteDriver` — no separate test double, the real implementation is exercised against an ephemeral DB.

---

## Tray icon

- Use Compose Multiplatform Desktop's built-in tray support (`Tray` inside the `application { }` block).
- Single click on the icon raises and focuses the main window. If the main window was closed, it is recreated.
- The application lifetime is owned by `application { }`, not by the main window. Closing the main window dispatches `MainWindowState.visible = false`; it does **not** call `exitApplication()`. Only the Quit menu item / `Cmd+Q` / `Alt+F4` calls `exitApplication()`.
- No quick-actions menu in v1 — click-to-open is the only interaction.

---

## Check-in prompt scheduler

- A long-lived coroutine started in `Main.kt` on app launch, scoped to the application's `CoroutineScope`. It does not stop when the main window closes.
- Reads `Settings.promptsEnabled`, `Settings.promptIntervalMinutes`, and `SettingsRepository.observeSnoozedUntil()` reactively. On any change, the loop recomputes its next-fire instant.
- Next-fire time is derived: `max(lastInteractionInstant + intervalMinutes, snoozedUntil ?: Instant.MIN)`. It is not persisted directly — it is recomputed at launch from `snoozedUntil` (persisted) plus the interval, so a restart neither bypasses nor lengthens an active snooze.
- When the next-fire instant is reached, the scheduler opens a Compose `Window` configured as:
  - `alwaysOnTop = true`
  - `focusable = true` (request focus on appear)
  - `undecorated = false`, centered on the primary screen
- On macOS, the window also sets `NSWindow.collectionBehavior |= [.canJoinAllSpaces, .fullScreenAuxiliary]` via JNA + Foundation calls so the prompt follows the user across desktop spaces. This is JVM-only code under `jvmMain/desktop/`.
- The prompt window does its own state collection from `TaskRepository.observeActiveSession()` to render the "Still working on X?" vs "What are you working on?" variant.
- Every user action on the prompt (Yes / Switch / Stop / Not right now / Snooze / OS close) updates `lastInteractionInstant`, which resets the schedule.

---

## Autostart on login

- Defined by one interface, lives in `jvmMain/data/`:
  ```kotlin
  interface AutostartManager {
      suspend fun isEnabled(): Boolean      // reads OS state
      suspend fun setEnabled(enabled: Boolean)
  }
  ```
- Three implementations, picked at runtime by `System.getProperty("os.name")`:
  - `MacAutostartManager` — wraps `SMAppService.mainAppService.register()` / `.unregister()`. macOS 13+ only. On macOS 12 or earlier, the Preferences toggle is disabled with a tooltip explaining the requirement.
  - `WindowsAutostartManager` — writes / removes `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\WorkTracker` by shelling out to `reg.exe`. Avoids a native registry-access dependency.
  - `LinuxAutostartManager` — writes / removes `~/.config/autostart/com.roideuniverse.worktracker.desktop`.
- State of truth is the OS. The DB-stored `autostart_enabled` reflects the user's intent and last known state; on Preferences open, the UI reads the OS and reconciles.
- The Preferences UI calls `setEnabled(...)` on toggle, then mirrors the new state into `SettingsRepository`.

---

## Preferences UI

- A second Compose `Window` opened on demand from a `MenuBar` item on the main window (`Preferences…` on macOS sits in the app menu via Compose's macOS menu integration).
- Lives in `commonMain/ui/preferences/`.
- Reads `SettingsRepository.observe()` for the four settings, plus `AutostartManager.isEnabled()` on open for the OS-reported state.
- Non-modal — can be open alongside the main window and the check-in prompt.
- Changes propagate live; no Apply button.

---

## Architecture

```
UI (Compose, commonMain)
  ├── main window (task list)
  ├── prompt window (check-in)
  └── preferences window
        observes Flow<…>
                │
                ▼
TaskRepository   SettingsRepository   (interfaces, commonMain)
        ▲                ▲
        │                │ implements
TaskRepositoryImpl   SettingsRepositoryImpl   (jvmMain)
        │                │
        ▼                ▼
            SQLDelight Database (task, session, setting)
                          │
                          ▼
              JDBC SQLite driver (Xerial, jvmMain)

In parallel:
  AutostartManager (interface, jvmMain) — Mac / Windows / Linux impls
  Prompt scheduler — long-lived coroutine in Main.kt, opens prompt window
  Tray icon — declared in the application { } block, opens main window
```

- The UI never depends on the implementation, only on the interfaces plus their data classes.
- Wiring (DB driver, schema, repository instances, autostart manager, scheduler, tray) lives in `Main.kt`. Once it grows past a screenful, factor a small `AppContainer` object — not a DI framework.

---

## Concurrency

- All DB writes go through `Dispatchers.IO` inside `TaskRepositoryImpl`.
- Reactive flows are exposed using SQLDelight's `Query.asFlow()` mapped through `mapToList(Dispatchers.IO)` (or `mapToOneOrNull`).
- Compose composables collect those flows on the Main dispatcher via `collectAsState`. There is no manual thread juggling above the repository.
- The active session's elapsed time displayed in the UI ticks via a `LaunchedEffect { while (true) { delay(1.seconds); … } }` reading `Clock.System.now()` against the session's `startedAt`. The DB is not polled for this — it's pure UI math.

---

## Time

- All persisted times are epoch millis (`Long`) in UTC. Conversion to local time happens at display time only.
- Use `kotlinx.datetime` (`Instant`, `LocalDate`, `TimeZone.currentSystemDefault()`) for all calendar math. Do not use `java.time.*` directly in `commonMain`.
- "Today's total" is computed as: sum of `min(ended_at_or_now, end_of_today_local) − max(started_at, start_of_today_local)` across each task's sessions, clipped to non-negative.

---

## Testing

- `kotlin.test` is the test framework (already wired up in `commonTest`).
- Repository tests run in `jvmTest` against `jdbc:sqlite::memory:`. They cover:
  - Create / rename / delete task
  - Start session (no other active)
  - Start session (another active — verify atomic stop+start)
  - Stop active session
  - Crash recovery: an active session row from a previous "run" is observed as the active session on a fresh `TaskRepositoryImpl` against the same DB
  - Today's total respects the local-midnight boundary
- `SettingsRepository` tests cover: defaults written on first run, each setter persists and re-emits via `observe()`, `snoozePromptsUntil` round-trips through `observeSnoozedUntil`.
- Prompt-scheduler tests run with a virtual clock (`kotlinx.coroutines.test.TestScope`) and verify: next-fire honours `intervalMinutes`, snooze pushes next-fire to `snoozedUntil`, an interaction resets the schedule, and disabling prompts halts firing.
- `AutostartManager` per-OS implementations are not unit-tested (they side-effect the host OS). Their integration is covered by manual smoke tests pre-release.
- UI tests are not required for v1. If they're added later, use the Compose Multiplatform UI test harness in `jvmTest`.

---

## Build & distribution

- `./gradlew :composeApp:run` for development.
- `./gradlew :composeApp:packageDistributionForCurrentOS` for a native installer (Dmg on macOS, Msi on Windows, Deb on Linux).
- `mainClass = "com.roideuniverse.worktracker.MainKt"`.
- `packageName = "com.roideuniverse.worktracker"`, `packageVersion = "1.0.0"`.

---

## Conventions

- Don't add a library, module split, or abstraction until something concrete demands it. Three similar lines is better than a premature abstraction.
- Don't add error handling for cases that can't happen. The DB lives in a single-user single-process app — no retries, no backoff, no circuit breakers.
- Don't write comments that describe *what* well-named code already says. Comments are reserved for non-obvious *why*: a constraint, an invariant, a workaround for a specific bug.
- Spec-first: any architectural decision lands in this file before the corresponding code.
