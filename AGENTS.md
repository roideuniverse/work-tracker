# work-tracker

work-tracker is a personal desktop time-tracking app built with Compose Multiplatform for Desktop. It records what the user is working on and how long, in a small local SQLite database. It is single-user and local-first — no accounts, no sync.

## Specs

**Read the specs before making any changes.** They are the source of truth.

- `specs/behavior.spec.md` — what the app does from the user's perspective
- `specs/coding.spec.md` — how the code is structured and constrained

Behavior spec describes *what*. Coding spec describes *how*. They do not overlap. If something conflicts, ask before proceeding.

## Architecture

- Compose Desktop app with three windows (main task list, periodic check-in prompt, preferences) plus a minimal OS-tray icon. The application lifetime is owned by `application { }`, not by any single window — closing the main window hides it but keeps timers and the prompt scheduler running.
- `TaskRepository` exposes task / session operations and reactive `Flow`s. `SettingsRepository` exposes the four user settings (autostart, prompts on/off, interval, default snooze) plus snooze state. UI observes; UI never touches the DB directly.
- A long-lived prompt-scheduler coroutine in `Main.kt` opens an always-on-top check-in window on each interval, derives next-fire from `interval` + `snoozedUntil`.
- An `AutostartManager` interface has per-OS implementations (`SMAppService` on macOS 13+, `reg.exe` shell-out on Windows, `~/.config/autostart/*.desktop` on Linux). State of truth is the OS, not the DB.
- Persistence is SQLite via SQLDelight. The DB lives in the per-OS app data directory and holds tasks, sessions, and settings.
- Active session state is persisted on every start/stop transition, so a crash never loses time.

## Project structure

Currently a single Gradle module Kotlin Multiplatform project. Only the JVM (desktop) target is enabled, but the KMP source-set layout is preserved so iOS / Android / web viewer targets can be added later (deferred — see backlog) without restructuring.

- `composeApp/` — the app module.
  - `src/commonMain/kotlin/` — domain models, repository interfaces, anything that should travel if more targets are added.
  - `src/jvmMain/kotlin/` — desktop entry point (`MainKt`), window shell, JVM-specific wiring (DB driver, app data dir).
  - `src/jvmTest/kotlin/` — desktop tests.

Additional Gradle modules are introduced only when a real boundary appears (e.g. extracting a `database` module if a second target needs the schema).

## Key constraints

- Specs are the source of truth — if code and spec disagree, the spec wins. Update the spec first, then the code.
- DB writes are serialized off the UI thread (`Dispatchers.IO`). The UI never blocks on disk.
- The active timer's running state is recoverable: a session row with `ended_at IS NULL` is the single source of truth for "this task is running right now".
- One task running at a time, unless the spec says otherwise (see `specs/behavior.spec.md` for the current rule).
- The app must survive being force-quit while a timer is running without losing the elapsed time up to the last commit.
- Library choices favor KMP-ready options so future targets aren't blocked (this is why the data layer is SQLDelight, not Exposed).
- Primary keys for `task` and `session` are **UUID v4 strings**, generated client-side at create time. Locally autoincrement INTEGERs would be simpler, but we want to be able to add multi-device CRDT sync later without a re-key migration. See `specs/coding.spec.md` § Why UUID primary keys.

## Build and run

- Language: Kotlin
- UI: Compose Multiplatform for Desktop (Material 3)
- Database: SQLite via SQLDelight (`app.cash.sqldelight:sqlite-driver`)
- Build: Gradle with Kotlin DSL
- JDK: 17+

Run the desktop app:

```shell
./gradlew :composeApp:run
```

Build native installers (Dmg / Msi / Deb):

```shell
./gradlew :composeApp:packageDistributionForCurrentOS
```

## Development approach

- **Specs are the source of truth.** The code is a build artifact of the spec, not the other way around. At any point in time, it must be possible to delete the entire codebase and regenerate it from the specs alone.
- Whenever a decision is made — architecture, behavior, constraint, edge case — update the relevant spec first, then write or update code. Never let the code diverge from the spec silently.
- If something exists in the code but not the spec, add it to the spec. If the spec changes, the spec is authoritative.
- Read the relevant spec sections before implementing a feature.
- When the spec is ambiguous, make a reasonable choice and note the assumption in the spec.
- Prioritize correctness and durability of recorded time over feature breadth — losing five minutes of tracked work is worse than missing a feature.
- Keep dependencies minimal. Personal apps that ship rarely shouldn't carry a framework's worth of code.
