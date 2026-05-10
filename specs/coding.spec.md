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
```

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

### In-memory variant (testing)

Repository tests use the in-memory SQLite URL `jdbc:sqlite::memory:` via the same `JdbcSqliteDriver` — no separate test double, the real implementation is exercised against an ephemeral DB.

---

## Architecture

```
UI (Compose, commonMain)
  observes Flow<…>
        │
        ▼
TaskRepository  (interface, commonMain)
        ▲
        │ implements
TaskRepositoryImpl  (jvmMain)
        │
        ▼
SQLDelight Database  (generated)
        │
        ▼
JDBC SQLite driver  (Xerial, jvmMain)
```

- The UI never depends on the implementation, only on the interface plus its data classes.
- Wiring (creating the DB driver, applying the schema, instantiating `TaskRepositoryImpl`) lives in `Main.kt` for now. If wiring grows past a screenful, factor a small `AppContainer` object — not a DI framework.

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
