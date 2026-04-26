# migrate-from-supervisord

**Load when:** the user wants to replace an existing `supervisord` setup with native `launchd`, or is migrating individual `[program:*]` blocks to LaunchAgents.

If `supervisord` is running only on macOS and its sole job is "respawn
this process when it dies", you already have that feature in the OS.
`launchd` is the native supervisor; `supervisord` on top of it is a
supervisor-of-supervisors. This workflow removes the extra layer. It
does not replace one tool with another — it deletes one.

Scope note: this applies to **macOS-only deployments**. If the same
`supervisord.conf` is shared with Linux hosts (or containers), that is
a different conversation — keep `supervisord` where it is the
cross-platform lowest common denominator, and only migrate the
Mac-exclusive programs.

## Why migrate

- `launchd` is the OS-native supervisor on macOS. Running
  `supervisord` on top of it duplicates work the kernel already does.
- One less moving part. One less service whose only job is starting
  other services. One less config language to remember.
- Logs land in `~/Library/Logs/<label>.log`, which is inspectable with
  the same tools (`tail`, `log show`, Console.app) as every other Mac
  service. No separate `supervisord`-specific log directory.
- `launchctl` integrates with the rest of the macOS service tooling
  (`log`, `ps`, `launchctl print`) in a way `supervisorctl` never
  will.

Real-world anchor: this skill was extracted from a production
migration of 60+ `supervisord`-managed processes to native
`LaunchAgent`s, which allowed the `supervisord` layer itself to be
uninstalled with no functional regression.

## Supervisord to plist field mapping

| `supervisord` (`supervisord.conf`) | `launchd` plist |
|---|---|
| `[program:x]` | `Label` = `com.example.x` |
| `command=/path/to/script arg1 arg2` | `ProgramArguments` array, one string per token |
| `autostart=true` | `RunAtLoad: true` |
| `autorestart=true` | `KeepAlive: { SuccessfulExit: false }` |
| `autorestart=unexpected` | `KeepAlive: { SuccessfulExit: false }` (same effect in practice) |
| `startretries=N` | `ThrottleInterval` (see note below — not a 1:1 mapping) |
| `startsecs=N` | no direct analogue; `launchd` uses `ThrottleInterval` as the minimum gap between respawns |
| `stdout_logfile=/path` | `StandardOutPath: /path` (but relocate under `~/Library/Logs/`) |
| `stderr_logfile=/path` | `StandardErrorPath: /path` |
| `environment=X="a",Y="b"` | `EnvironmentVariables` dict |
| `user=username` | `UserName` — **LaunchDaemons only**; for LaunchAgents the user is implicit |
| `directory=/path` | `WorkingDirectory: /path` |
| `process_name=%(program_name)s` | no analogue; `launchd` uses `Label` as the identity |
| `[group:x]` | no analogue (see Gotchas) |
| `[eventlistener:x]` | no analogue (see Gotchas) |

Note on retries and throttling: `supervisord`'s `startretries` is a
counter — after N failed starts within a window, it gives up. `launchd`
does not give up; it uses `ThrottleInterval` (seconds, default 10) as
a minimum gap between respawns and keeps trying. If you want "stop
trying after N failures", that has no native equivalent — the closest
you get is setting a large `ThrottleInterval` (say, 300) so a broken
program doesn't hot-loop. This is usually a feature, not a regression:
`supervisord` silently exhausting its retry counter is exactly the
kind of latent failure that makes the next on-call person miserable.

## Worked example

A fictional `supervisord` program that runs a Python webhook worker:

```ini
[program:webhook-worker]
command=/Users/you/apps/webhook-worker/venv/bin/python -u worker.py
directory=/Users/you/apps/webhook-worker
autostart=true
autorestart=true
startsecs=5
startretries=3
stdout_logfile=/var/log/webhook-worker.out.log
stderr_logfile=/var/log/webhook-worker.err.log
environment=WEBHOOK_PORT="8080",LOG_LEVEL="info"
user=you
```

The equivalent LaunchAgent at
`~/Library/LaunchAgents/com.example.webhook-worker.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.webhook-worker</string>

    <key>ProgramArguments</key>
    <array>
        <string>/Users/you/apps/webhook-worker/venv/bin/python</string>
        <string>-u</string>
        <string>worker.py</string>
    </array>

    <key>WorkingDirectory</key>
    <string>/Users/you/apps/webhook-worker</string>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <dict>
        <key>SuccessfulExit</key>
        <false/>
    </dict>

    <key>ThrottleInterval</key>
    <integer>10</integer>

    <key>StandardOutPath</key>
    <string>/Users/you/Library/Logs/com.example.webhook-worker.log</string>

    <key>StandardErrorPath</key>
    <string>/Users/you/Library/Logs/com.example.webhook-worker.log</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>WEBHOOK_PORT</key>
        <string>8080</string>
        <key>LOG_LEVEL</key>
        <string>info</string>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin</string>
    </dict>
</dict>
</plist>
```

Three things worth noting about the transform:

1. `command=` in `supervisord` is a single string; `ProgramArguments`
   is an array. Split on whitespace manually. `launchd` does not run
   a shell.
2. Logs moved from `/var/log/` (which requires root for a user-level
   service) to `~/Library/Logs/`. Both stdout and stderr point to the
   same file — merged logs are easier to read and `launchd` interleaves
   them cleanly.
3. `user=you` becomes nothing: LaunchAgents in `~/Library/LaunchAgents/`
   already run as the owning user. `UserName` is a LaunchDaemon field.

## Cutover procedure

Migrate one program at a time. Do not try to flip all of them
simultaneously.

```bash
# 1. Stop the program under supervisord and confirm it is down
supervisorctl stop webhook-worker
ps -ef | grep webhook-worker          # confirm no orphan process

# 2. Remove it from supervisord so supervisord will not restart it
supervisorctl remove webhook-worker

# 3. Validate the new plist BEFORE bootstrap
plutil -lint ~/Library/LaunchAgents/com.example.webhook-worker.plist

# 4. Bootstrap into the user's GUI domain (absolute path is required)
launchctl bootstrap gui/$(id -u) \
  /Users/you/Library/LaunchAgents/com.example.webhook-worker.plist

# 5. Verify it is alive (PID > 0 means running; "-" means exited)
launchctl list | grep com.example.webhook-worker

# 6. Watch the log and confirm real output
tail -f ~/Library/Logs/com.example.webhook-worker.log
# Press Ctrl+C to exit when satisfied with the output.
```

Absolute paths matter for `bootstrap`. `~/Library/...` and relative
paths both fail with opaque errors. See `debugging-failed-agents.md`
if the bootstrap fails.

If the service comes up clean, move on to the next program. If it
doesn't, `bootout` it and go back to `supervisord` while you debug —
the `supervisord` program is already unregistered, so re-add it with
`supervisorctl reread && supervisorctl add webhook-worker` to restore
the original state.

## Retiring supervisord itself

Once every program has been migrated and has been running stably
under `launchd` for long enough that you trust it, you can uninstall
`supervisord`.

```bash
# If supervisord was running via brew services
brew services stop supervisor

# If supervisord was running via its own LaunchAgent/Daemon
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/org.supervisord.plist
# or
sudo launchctl bootout system /Library/LaunchDaemons/org.supervisord.plist

# Archive the config before deleting it (you will want to reference this later)
sudo tar -czf ~/supervisord-archive-$(date +%Y%m%d).tgz \
  /etc/supervisord.conf /etc/supervisord.d/ 2>/dev/null
sudo rm -rf /etc/supervisord.conf /etc/supervisord.d/

# Verify no orphans
ps -ef | grep supervisord             # should be empty (or only the grep itself)

# Remove the package
brew uninstall supervisor
```

Archive the config before deletion even if you are sure you are done.
A `tar -czf` of the old config directory costs nothing and has saved
at least one migration from a "wait, what was the command line for
that one?" moment.

## Migration case study

A production automation system had around 60 `supervisord`-managed
processes (which became 62 `LaunchAgent`s after the split): webhook
consumers, pollers, queue workers, and scheduled batch jobs. The migration replaced each `[program:*]`
block with an individual LaunchAgent under `~/Library/LaunchAgents/`
using the mapping above, cut over one program at a time, and
eventually removed the `supervisord` install entirely. Logs
consolidated to `~/Library/Logs/<label>.log`, one file per program,
inspectable with the same `tail` commands as every other service on
the machine. Respawn behavior became more predictable because
`launchd`'s `ThrottleInterval` is OS-level and does not "give up" the
way `supervisord`'s `startretries` counter sometimes did silently. No
measurable difference in CPU or memory overhead — both supervisors
are cheap — but one fewer process, one fewer log directory, one
fewer set of `supervisorctl` commands to remember.

## Gotchas

- **`[group:X]` has no direct analogue.** `supervisord` groups let you
  start/stop several programs as a unit. `launchd` has no concept of
  job groups. Migrate each program individually; if you need "stop
  all of them", write a small shell script that calls `launchctl
  kickstart -k` on each label.
- **Shared log files get split.** If several `supervisord` programs
  wrote to the same log file, split them: each `launchd` label gets
  its own `~/Library/Logs/<label>.log`. Merged logs are a
  `supervisord`-specific convenience; on Mac it is not idiomatic.
- **`[eventlistener:X]` has no launchd equivalent.** The `supervisord`
  eventlistener extension (programs that receive process-state events
  over a pipe) has no direct counterpart. If you rely on this, either
  refactor the listener into a poller that inspects `launchctl list`
  output on a `StartInterval`, or keep that single service on
  `supervisord` and migrate everything else.
- **`%(here)s` and other interpolations don't exist.** Any
  `supervisord` config that interpolates paths relative to the config
  file must be expanded to absolute paths in the plist.
- **`numprocs=N` has no analogue.** If a `supervisord` program spawned
  N workers via `numprocs`, create N plists:
  `com.example.worker.0.plist`, `com.example.worker.1.plist`, …. Each
  gets its own `Label` and its own log file.
