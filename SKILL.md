---
name: launchd-orchestrator
description: Build, schedule, and debug macOS background services with
  launchd. Use this skill when the user asks about LaunchAgent,
  LaunchDaemon, "macOS service", "background service mac", a plist that
  is "not loading" or "not starting", a Python or Node script that
  "doesn't stay alive", "launchctl bootstrap failed", replacing cron on
  macOS, or migrating supervisord / systemd / pm2 to launchd. Covers
  plist anatomy, scheduling patterns (KeepAlive, StartInterval,
  StartCalendarInterval), the fork-and-exit trap, log placement, and
  supervisord-to-launchd migration. Battle-tested on 62 LaunchAgents in
  production, including a full retirement of supervisord.
license: MIT
---

# launchd-orchestrator

macOS `launchd` is the right tool for background services on Mac, and
a confusing one. Most pain points come from a handful of recurring
traps: the fork-and-exit, the KeepAlive misuse, logs that vanish into
`/tmp`, plists that pass `plutil` but fail on `bootstrap`. This skill
walks through them.

Experience behind the skill: 62 LaunchAgents running continuously in a
production automation system (impulsoIA), including a full retirement
of a supervisord layer that had been duplicating work `launchd` was
already doing natively.

## When to activate

- The user is creating a new background service on macOS (Python, Node,
  shell, binary — any).
- A `.plist` is not loading, not running, or respawning forever.
- The service launches but "dies after a few seconds" (usually a
  fork-and-exit issue).
- Logs are empty or missing and the user can't tell if the process ever
  ran.
- The user wants to **replace cron, supervisord, pm2, or systemd-style
  setups** with native `launchd`.
- `launchctl bootstrap`, `bootout`, or `enable` is returning confusing
  errors ("Input/output error", "Operation not permitted", "Service is
  disabled", "already loaded").

## Non-negotiable principles

These are non-negotiable because every one of them corresponds to an
incident in the field. Do them every time.

1. **`plutil -lint` every plist before `bootstrap`.** A malformed plist
   is rejected silently on older macOS versions and surfaces as a
   generic failure. Catching a typo with `plutil -lint` takes two
   seconds and saves thirty minutes of debugging.
2. **For long-running foreground processes, ensure the script does NOT
   daemonize itself.** Use `exec` in shell scripts to replace the
   parent process. For Python web servers (Flask, FastAPI, gunicorn),
   use foreground mode (e.g. `gunicorn --workers 1` without
   `--daemon`). For any application that forks by default, find its
   `--foreground` or `--no-daemon` flag. If your script daemonizes
   itself, `launchd` sees it as "exited" and respawns it forever — see
   `workflows/common-pitfalls.md`.
3. **`KeepAlive: true` alone is not "restart on crash".** The default
   is "always keep alive", which means `launchd` also respawns on
   `exit 0`. If you want "only restart on crash", use
   `KeepAlive: { SuccessfulExit: false }`. This is a common source of
   respawn loops when a script legitimately finishes its work.
4. **`StandardOutPath` and `StandardErrorPath` go somewhere you can
   find them six months from now.** `~/Library/Logs/<label>.log` is
   the canonical choice. `/tmp/` is deleted on reboot and hides bugs.
   `/var/log/` requires root. Empty logs are a debugging dead end.
5. **After `launchctl bootstrap`, confirm the service with
   `launchctl list | grep <label>`.** A PID `>0` means it is alive.
   A PID of `-` means it exited; an exit status `!= 0` means it
   failed. Missing from the list means the bootstrap silently failed
   → debug with `workflows/debugging-failed-agents.md`.

## Referenced workflows

Load the specific workflow when the relevant scenario applies — do not
flood context with all of them at once.

- **`workflows/basics-and-anatomy.md`** — Load when the user is new to
  `launchd` or asks "what is the difference between LaunchAgent and
  LaunchDaemon". Covers the three directory locations, plist anatomy,
  ownership rules, and the lifecycle.
- **`workflows/create-an-agent.md`** — Load when the user is building
  a new service from scratch. Step-by-step: write script → plist →
  `plutil -lint` → `bootstrap` → verify.
- **`workflows/schedule-patterns.md`** — Load when the user is choosing
  between KeepAlive, StartInterval, StartCalendarInterval, RunAtLoad,
  and combinations. Each pattern has a specific use case and a
  characteristic failure mode.
- **`workflows/migrate-from-supervisord.md`** — Load when the user has
  an existing supervisord setup and wants to replace it. Includes the
  supervisord-to-plist mapping table and a case study from production.
- **`workflows/debugging-failed-agents.md`** — Load when a plist is
  not starting, not staying alive, logs are empty, or `launchctl` is
  returning opaque errors. Forensic commands and decision tree.
- **`workflows/common-pitfalls.md`** — Load when the standard flow is
  hitting friction or preemptively for first-time users. Five real
  pitfalls with symptoms + fix.

## Standard flow (create → maintain)

1. **Scope.** Decide: is this a LaunchAgent (runs as the logged-in
   user) or a LaunchDaemon (runs as root, system-wide)? 95% of the
   time the answer is Agent. See `workflows/basics-and-anatomy.md` if
   unsure.
2. **Write the script first.** Not the plist. Make sure the script
   runs correctly when invoked directly from a shell. If it
   daemonizes, fix that now — you want foreground execution with
   stdout/stderr going to the terminal.
3. **Pick a scheduling pattern** (see `workflows/schedule-patterns.md`).
   KeepAlive for daemons, StartInterval for polling, StartCalendarInterval
   for cron-like, RunAtLoad for one-shot-at-login.
4. **Write the plist** following the canonical template in
   `workflows/create-an-agent.md` (which respects all five
   non-negotiable principles).
5. **Validate**: `plutil -lint ~/Library/LaunchAgents/<label>.plist`.
6. **Bootstrap**: `launchctl bootstrap gui/$(id -u)
   ~/Library/LaunchAgents/<label>.plist`.

   Note: `launchctl bootstrap` requires the absolute path to the
   plist. Relative paths or shell expansions like `~/...` will fail
   with confusing errors.
7. **Verify**: `launchctl list | grep <label>`. PID > 0 = alive.
8. **Tail the log**: `tail -f ~/Library/Logs/<label>.log`. Confirm the
   script is actually running — many scripts pass the plist validation
   but fail on first real invocation due to env / path / dependency
   issues.
9. **Document**: label, location, purpose, schedule, log path. When
   you come back in six months, you'll thank yourself.

## When something fails

- **Plist refuses to bootstrap**: go to
  `workflows/debugging-failed-agents.md` section "Bootstrap errors".
- **Service starts but dies immediately**: 90% chance it's fork-and-exit.
  See `workflows/common-pitfalls.md` Pitfall 1.
- **Service respawns in a tight loop**: either fork-and-exit (see
  above) or `KeepAlive: true` without `SuccessfulExit: false` and the
  script is exiting cleanly. See `workflows/schedule-patterns.md` on
  KeepAlive nuances.
- **Logs are empty**: the script is either not running at all, or
  buffering stdout. Use `python3 -u` for Python, or flush explicitly.
  See `workflows/debugging-failed-agents.md`.
- **You changed the plist and nothing happened**: editing the file does
  not reload the service. `launchctl bootout` + `bootstrap` — always.

## Scope (v1)

This release covers:

- User-level LaunchAgents (most common case)
- Foreground and scheduled Python / Node / shell scripts
- Migration from supervisord
- The five scheduling patterns listed above
- Debugging: start failures, respawn loops, empty logs

## Roadmap (v2)

- LaunchDaemons (system-wide, root-level)
- `WatchPaths` for file-system-triggered runs
- `Sockets` for launchd-activated network services
- IPC patterns between LaunchAgents
- Migration from cron, pm2, and process-managers without native
  respawn

## License

MIT — see `LICENSE`.
