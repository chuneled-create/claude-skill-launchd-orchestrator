# Schedule patterns

**Load when:** the user needs to pick between `KeepAlive`, `StartInterval`, `StartCalendarInterval`, `RunAtLoad`, or `WatchPaths` — or is debugging a respawn loop caused by combining two patterns.

`launchd` exposes five primary ways to trigger a job. Most real services
use one of them; a handful legitimately combine two. Picking the wrong
pattern — or combining two that fight each other — is the most common
source of respawn loops and "why is this firing twice" bugs.

## Decision guide

- Daemon that should always be running (web server, worker, queue
  consumer) → `KeepAlive` with `SuccessfulExit: false`.
- Poll every N seconds (health check, cheap periodic task) →
  `StartInterval`.
- Cron-like schedule (daily report at 09:00, hourly sync) →
  `StartCalendarInterval`.
- One-time setup at login → `RunAtLoad`.
- File/directory-triggered → `WatchPaths` (see note below).

If the description of your service needs the word "and" (e.g. "runs at
login **and** every 5 minutes"), you are combining patterns — read the
matrix at the end of this file before writing the plist.

## 1. `RunAtLoad`

Fires the job exactly once, at the moment the agent is loaded. For a
user-level LaunchAgent under `gui/<uid>`, that is the user login (or
the moment `launchctl bootstrap` runs). For a LaunchDaemon, it's
system bootstrap.

```xml
<key>RunAtLoad</key>
<true/>
```

**Use case.** One-shot initialization that must happen per session:
priming a cache, warming a local model, writing a session-scoped token,
running a "I am alive" ping at login.

**Failure mode.** Users expect `RunAtLoad` to re-fire if they edit the
plist or re-save it. It won't. `launchd` only evaluates `RunAtLoad` on
a fresh load, so re-running requires:

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.example.myapp.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.myapp.plist
```

Without the bootout/bootstrap pair, nothing happens and the user blames
the plist. See `common-pitfalls.md` Pitfall 5.

## 2. `KeepAlive`

The "keep running" directive. It comes in three meaningfully different
shapes, and the difference matters.

### 2a. `KeepAlive: true` — respawn regardless of exit code

```xml
<key>KeepAlive</key>
<true/>
```

Means literally "always alive". If the process exits — for any reason,
including a clean `exit 0` — `launchd` will respawn it. This is
appropriate for a long-running foreground daemon that should never
voluntarily terminate (e.g. a `gunicorn` worker, a Node server, a
message queue consumer).

**Failure mode.** Dropped onto a script that does its work and exits
cleanly, this creates a tight respawn loop. CPU is usually fine, but
the system log shows the service starting over and over. Nothing is
wrong with the script — it finished correctly — but `launchd` keeps
bringing it back. See `common-pitfalls.md` Pitfall 2.

### 2b. `KeepAlive: { SuccessfulExit: false }` — restart on crash

```xml
<key>KeepAlive</key>
<dict>
  <key>SuccessfulExit</key>
  <false/>
</dict>
```

Respawn **only** when the process exits with a non-zero status. A
clean `exit 0` is treated as "the work is done, leave it alone". This
is what 90% of users actually mean when they say "restart on crash".

Use this for foreground daemons where a clean shutdown is a legitimate
signal (SIGTERM during logout, graceful reload, etc.) and a non-zero
exit is a crash worth restarting.

### 2c. `KeepAlive: { Crashed: true }` — restart only on signal

```xml
<key>KeepAlive</key>
<dict>
  <key>Crashed</key>
  <true/>
</dict>
```

Narrower than `SuccessfulExit: false`. Only respawns when the process
was terminated by an uncaught signal (SIGSEGV, SIGBUS, SIGABRT, etc.).
A non-zero exit from the process itself (e.g. Python raising
`SystemExit(1)`) does **not** trigger a restart. Useful when the
service has its own retry logic for application-level errors and you
want `launchd` to handle only hard crashes.

### 2d. Other `KeepAlive` conditions

- `KeepAlive: { NetworkState: true }` — keep the job alive only while
  the machine has network. Use this if your service has no value
  offline and you'd rather not burn respawns during Wi-Fi dropouts.
- `KeepAlive: { PathState: { "/path": true } }` — keep alive only
  while a path exists (or does not exist). Use this if the service
  depends on an externally-mounted volume or a lockfile.

Both are niche. Reach for them only when the semantics line up exactly
— the debugging story when they don't is miserable.

## 3. `StartInterval`

Fire the job every N seconds from load time. The job does its work,
exits, and `launchd` waits N seconds before running it again.

```xml
<key>StartInterval</key>
<integer>300</integer>
```

**Use case.** Polling a remote endpoint, running a cheap sync, emitting
a heartbeat, flushing a buffer. Any task that is small, idempotent, and
repeats at a simple cadence.

**Failure mode.** Combined with `KeepAlive: true`, `launchd` schedules
the next interval run **and** tries to respawn the current one, since
the clean exit after each run looks like an unexpected termination.
Result: either constant respawning or confusing double-fires. Do not
combine `StartInterval` with `KeepAlive: true`.

If you need "runs every N seconds AND restarts if it crashes
mid-interval", the right combination is:

```xml
<key>StartInterval</key>
<integer>300</integer>
<key>KeepAlive</key>
<dict>
  <key>SuccessfulExit</key>
  <false/>
</dict>
```

Clean exits between intervals are respected; crashes mid-run are
respawned immediately.

## 4. `StartCalendarInterval`

Cron-like scheduling. Fire the job at specific wall-clock times.

```xml
<key>StartCalendarInterval</key>
<dict>
  <key>Hour</key>
  <integer>9</integer>
  <key>Minute</key>
  <integer>0</integer>
  <key>Weekday</key>
  <integer>1</integer>
</dict>
```

This example fires at 09:00 every Monday. Any field you omit is
treated as "every" for that unit — so a dict with just `Hour: 9` and
`Minute: 0` fires at 09:00 every day.

### Fields

| Field     | Range      | Notes                                            |
|-----------|------------|--------------------------------------------------|
| `Minute`  | 0–59       | Minute of the hour.                              |
| `Hour`    | 0–23       | 24-hour clock.                                   |
| `Day`     | 1–31       | Day of the month.                                |
| `Weekday` | 0–7        | 0 **and** 7 both mean Sunday. Mon=1 … Sat=6.     |
| `Month`   | 1–12       | January=1.                                       |

### Weekday gotcha

Both `0` and `7` are Sunday. If you want "every weekday 09:00 Mon–Fri"
you do **not** write `Weekday: 1-5` — that syntax does not exist. You
supply an **array of dicts**, one per day:

```xml
<key>StartCalendarInterval</key>
<array>
  <dict>
    <key>Hour</key><integer>9</integer>
    <key>Minute</key><integer>0</integer>
    <key>Weekday</key><integer>1</integer>
  </dict>
  <dict>
    <key>Hour</key><integer>9</integer>
    <key>Minute</key><integer>0</integer>
    <key>Weekday</key><integer>2</integer>
  </dict>
  <dict>
    <key>Hour</key><integer>9</integer>
    <key>Minute</key><integer>0</integer>
    <key>Weekday</key><integer>3</integer>
  </dict>
  <dict>
    <key>Hour</key><integer>9</integer>
    <key>Minute</key><integer>0</integer>
    <key>Weekday</key><integer>4</integer>
  </dict>
  <dict>
    <key>Hour</key><integer>9</integer>
    <key>Minute</key><integer>0</integer>
    <key>Weekday</key><integer>5</integer>
  </dict>
</array>
```

Verbose, but unambiguous. An array of dicts is also how you express
"09:00 and 17:00" or "every hour at :15 and :45".

### Missed fires

If the Mac is asleep at the scheduled time, `launchd` will fire the
job when the machine wakes, **once**, regardless of how many
occurrences were missed. Do not rely on `StartCalendarInterval` for
strict auditing schedules on machines that sleep.

## 5. `WatchPaths`

Fires the job when a file or directory changes.

```xml
<key>WatchPaths</key>
<array>
  <string>/Users/me/Dropbox/inbox</string>
</array>
```

Use case: react to a dropped file, re-run a build when a config
changes. This is a v2 scenario in the current skill scope — see the
roadmap in `SKILL.md`. Mentioned here for completeness so you do not
reach for a polling hack when `WatchPaths` is the right primitive.

## Combination matrix

Rows and columns are the four primary patterns. Cells describe what
happens when you include both keys in the same plist.

|                           | `RunAtLoad`         | `KeepAlive: true`        | `KeepAlive: {SuccessfulExit:false}` | `StartInterval`         | `StartCalendarInterval` |
|---------------------------|---------------------|--------------------------|-------------------------------------|-------------------------|-------------------------|
| **`RunAtLoad`**           | —                   | OK (common combo)        | OK (common combo)                   | OK (fires at load then every N s) | OK (fires at load then on schedule) |
| **`KeepAlive: true`**     | OK (common combo)   | —                        | Redundant — pick one                | Avoid: double-triggering, respawn fights interval | Avoid: service is either always-on or scheduled, not both |
| **`KeepAlive: {SuccessfulExit:false}`** | OK (common combo) | Redundant — pick one | —                                   | OK (restart on crash mid-interval) | OK (restart on crash mid-run) |
| **`StartInterval`**       | OK                  | Avoid: respawn loop      | OK                                  | —                       | Avoid: two schedulers on one job |
| **`StartCalendarInterval`** | OK                | Avoid                    | OK                                  | Avoid                   | —                       |

Reading the matrix:

- **"OK (common combo)"** means this pair is canonical and you will see
  it in most real plists. `RunAtLoad` + `KeepAlive` is the classic
  always-on daemon.
- **"Redundant — pick one"** means `launchd` will accept the plist,
  but one of the keys is doing nothing useful. Simplify.
- **"Avoid"** means the two patterns fight each other and you will get
  unexpected behavior — respawn loops, double-fires, or silent
  suppression.

When in doubt, write the service as one pattern first, confirm it
behaves, then add the second key only if the first pattern demonstrably
doesn't cover the case. See `common-pitfalls.md` for the failure modes
each wrong combination produces.
