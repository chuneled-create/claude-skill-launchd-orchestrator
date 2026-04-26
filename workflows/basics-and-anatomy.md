# basics-and-anatomy

**Load when:** the user is new to `launchd`, needs to decide between LaunchAgent and LaunchDaemon, or wants the plist anatomy reference.

Foundational reference for `launchd` on macOS. Read this before writing
your first plist, or when you need to remember why a LaunchDaemon isn't
allowed to open a window.

## The three directory locations

`launchd` looks for jobs in three specific directories. Which directory
you choose determines who runs the job, when it starts, and whether it
can talk to the GUI.

| Directory | Job type | Runs as | When | GUI context |
|---|---|---|---|---|
| `~/Library/LaunchAgents/` | LaunchAgent | the logged-in user | at that user's login | yes |
| `/Library/LaunchAgents/` | LaunchAgent | each user that logs in | at their login | yes |
| `/Library/LaunchDaemons/` | LaunchDaemon | `root` (or the `UserName` you set) | at system boot | no |

A fourth location exists — `/System/Library/...` — but that is reserved
for Apple. Do not put your plists there.

## The 95/5 rule

**95% of real jobs are user LaunchAgents in `~/Library/LaunchAgents/`.**
If you are automating something on your own machine, writing a Python
worker, scheduling a fetch, running a local web server on port 8080,
the answer is a user LaunchAgent. Don't reach for LaunchDaemon because
it "sounds more serious". Daemons introduce root, GUI isolation, and
permission problems you don't need.

The 5% where a Daemon is correct is covered in the decision table at
the bottom of this file.

## Plist anatomy

A plist is an XML file with one top-level `<dict>`. Below is a minimal
valid LaunchAgent plist.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.myapp</string>

    <key>ProgramArguments</key>
    <array>
        <string>/Users/you/apps/myapp/run.sh</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <dict>
        <key>SuccessfulExit</key>
        <false/>
    </dict>

    <key>StandardOutPath</key>
    <string>/Users/you/Library/Logs/com.example.myapp.log</string>

    <key>StandardErrorPath</key>
    <string>/Users/you/Library/Logs/com.example.myapp.log</string>

    <key>WorkingDirectory</key>
    <string>/Users/you/apps/myapp</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin</string>
    </dict>
</dict>
</plist>
```

Field by field:

- **`Label`** — unique identifier in reverse-DNS form. Must match the
  filename (`com.example.myapp` → `com.example.myapp.plist`). Two jobs
  with the same label cannot coexist in the same domain.
- **`ProgramArguments`** — array of strings. First element is the
  executable, the rest are argv. Use absolute paths. `launchd` does
  not run the shell; `$HOME`, `~`, and shell expansion do not work
  here. If you need a shell, invoke `/bin/bash -c "..."` explicitly,
  but prefer a script file.
- **`RunAtLoad`** — start the job once as soon as it is bootstrapped
  (and on every subsequent login/boot). True for most services. False
  if you want the job loaded but only triggered by
  `StartInterval` / `StartCalendarInterval`.
- **`KeepAlive`** — respawn policy. As a plain boolean it means "keep
  alive no matter what" (including after clean exits). As a dict, you
  get conditions: `SuccessfulExit: false` means "restart only if the
  process exited non-zero or was killed". See `schedule-patterns.md`.
- **`StandardOutPath` / `StandardErrorPath`** — absolute file paths for
  stdout and stderr. Canonical location is
  `~/Library/Logs/<label>.log`. Never `/tmp` (wiped on reboot), never
  `/var/log` for an Agent (permissions). You can point both to the
  same file.
- **`WorkingDirectory`** — cwd for the process. Without this, cwd is
  `/`, which breaks relative imports, local `.env` loading, and
  SQLite files next to the script.
- **`EnvironmentVariables`** — dict of env vars. `launchd` starts with
  a very minimal environment — often no `PATH`. If your script calls
  `python3` or `node` without an absolute path, set `PATH` here.
- **`UserName`** — LaunchDaemons only. Specifies the user to run as.
  Ignored on LaunchAgents. If omitted on a Daemon, the job runs as
  `root`.

There are more keys (`ThrottleInterval`, `Nice`, `SoftResourceLimits`,
`WatchPaths`, `Sockets`, etc.). The nine fields above cover nearly
every real-world job.

## Domain targets for `launchctl`

Modern `launchctl` subcommands (`bootstrap`, `bootout`, `kickstart`,
`print`, `enable`, `disable`) take a **domain target** as their first
argument. The domain encodes who owns the job.

| Target | What it is | Maps to directory |
|---|---|---|
| `gui/<uid>` | the GUI session for user `<uid>` | `~/Library/LaunchAgents/` and `/Library/LaunchAgents/` |
| `user/<uid>` | the background session for user `<uid>` (no GUI) | rarely used directly; mostly for per-user daemons |
| `system` | the root/system session | `/Library/LaunchDaemons/` |

You almost always want `gui/$(id -u)` for LaunchAgents and `system` for
LaunchDaemons.

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.myapp.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.example.myapp.plist
```

## Lifecycle

A `launchd` job moves through three stages, which are independent of
each other.

1. **Bootstrap** — the plist is registered with a domain. `launchd`
   now knows the job exists. If `RunAtLoad` is true, it starts
   immediately. If a schedule is set, `launchd` starts tracking it.
2. **Runtime supervision** — `launchd` is the parent process. It
   watches exits, applies `KeepAlive` / `ThrottleInterval`, handles
   signals, and collects stdout/stderr into the paths you set.
3. **Bootout** — the plist is unregistered from the domain. The job
   stops and `launchd` forgets about it. The file on disk still
   exists; it is just no longer loaded.

A separate axis is **enable / disable**. A job can be bootstrapped but
disabled, in which case `launchd` will not start it. `launchctl
disable gui/$(id -u)/com.example.myapp` persists across boots. This is
distinct from bootout — a disabled job is still registered, just
suppressed. The confusing error "Service is disabled" on a fresh
bootstrap usually means a previous `disable` call is still in effect;
clear it with `launchctl enable gui/$(id -u)/com.example.myapp`.

## Ownership and permissions

- **LaunchAgents in `~/Library/LaunchAgents/`** must be owned by the
  user whose home directory they live in. A plist owned by `root` in
  a user's `LaunchAgents` directory is a common failure mode after
  copying files with `sudo`. Fix with `chown`.
- **LaunchDaemons in `/Library/LaunchDaemons/`** must be owned by
  `root:wheel` with mode `644`. Anything else and `launchctl
  bootstrap system` will refuse, usually with a generic error.

```bash
# Fix LaunchAgent ownership
chmod 644 ~/Library/LaunchAgents/com.example.myapp.plist

# Fix LaunchDaemon ownership
sudo chown root:wheel /Library/LaunchDaemons/com.example.myapp.plist
sudo chmod 644 /Library/LaunchDaemons/com.example.myapp.plist
```

## macOS version note

`launchctl load` and `launchctl unload` are deprecated. Use
`launchctl bootstrap` and `launchctl bootout`. The old commands still
work on current macOS but silently skip some validation and produce
less useful errors. Default to the modern forms.

## When to choose Agent vs Daemon

Start from LaunchAgent and only escalate to LaunchDaemon if the answer
to any of these is yes.

| Question | Yes → Daemon | No → Agent |
|---|---|---|
| Must it run before any user logs in? | Daemon | Agent |
| Must it keep running after the user logs out? | Daemon | Agent |
| Does it need to run as `root` (bind port <1024, write to `/etc`, etc.)? | Daemon | Agent |
| Does it need access to the GUI session (notifications, screen capture, accessibility)? | Agent (Daemon cannot) | Agent |
| Does it need the user's keychain, env, or home directory? | Agent (Daemon won't have them) | Agent |

If every answer is "No → Agent", make it an Agent. If you have a mix,
you probably want two jobs: a small Daemon doing the privileged bit
and an Agent doing the user-facing bit.
