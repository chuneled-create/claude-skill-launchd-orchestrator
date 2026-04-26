# debugging-failed-agents

**Load when:** a plist refuses to bootstrap, a job dies immediately, PID flickers in a respawn loop, or `~/Library/Logs/<label>.log` stays empty while the service shows as running.

Forensic reference for when a `launchd` job refuses to start, dies
immediately, respawns in a loop, or runs with empty logs. Start at the
top of the decision tree, narrow to the failure class, then use the
commands in the matching section.

## Top of the tree: what kind of failure is this?

Pick the branch that matches the symptom. Each branch has its own
section below.

- **`launchctl bootstrap` itself returned an error** — the plist was
  rejected before `launchd` ever tried to run the program. Go to
  **Bootstrap errors**.
- **Bootstrap succeeded but `launchctl list | grep <label>` shows the
  service is not running** (empty result, or PID `-` with a non-zero
  last exit code) — the program ran and died, or never really started.
  Go to **Runtime failures**.
- **Service is running (PID > 0) but `~/Library/Logs/<label>.log` is
  empty or missing** — the program is alive but not producing visible
  output. Go to **Log visibility**.
- **Service is running but the PID changes every few seconds**
  (`launchctl list | grep <label>` shows a different PID each time you
  run it) — respawn loop. Go to **Respawn loops**.

If none of those match cleanly, or the state is too tangled to reason
about, jump to **Escape hatch: rebuild from scratch**.

## Bootstrap errors

These are errors from `launchctl bootstrap` itself. The plist was
rejected. The program never ran. Each row is a verbatim error string
you might see, what it really means, and how to fix it.

| Error | Cause | Fix |
|---|---|---|
| `Bootstrap failed: 5: Input/output error` | Malformed plist — bad XML, wrong type, unbalanced tags. | `plutil -lint <path>`. On Ventura+ also run `plutil -convert xml1 <path> -o /dev/stdout` — the re-serialization catches subtler errors older `plutil` skips. |
| `Load failed: 5: Input/output error` | Same as above, from the deprecated `launchctl load`. Switch to `bootstrap`. | Same as above. |
| `Bootstrap failed: 1: Operation not permitted` | Permission/ownership issue on the plist or one of its parent directories. | For LaunchAgents: the plist must be owned by the invoking user, mode `644`. For LaunchDaemons: must be `root:wheel`, mode `644`. `chown` and `chmod` accordingly. |
| `Bootstrap failed: 37: Service is disabled` | Someone (possibly you, earlier) ran `launchctl disable` against this label, and the disable persisted. | `launchctl enable gui/$(id -u)/<label>`, then re-bootstrap. The disable flag is stored separately from the plist, so deleting and re-creating the file does not clear it. |
| `Bootstrap failed: 17: File exists` / `service already bootstrapped` | The job is already loaded in this domain. | `launchctl bootout gui/$(id -u) <path>` first, then `bootstrap`. Editing the plist file does not reload — you must bootout and bootstrap. |
| `Path had bad ownership/permissions` | The plist, or one of its parent directories, has group or world write bits set. | `chmod 644 <path>`. Check `~/Library/` and `~/Library/LaunchAgents/` are not `777`. `sudo chown -R` after a copy is a common cause. |
| `Could not find specified service` (from `bootout` or `kickstart`) | The label is not currently loaded in this domain. | Check `launchctl list \| grep <label>` first. If it's not there, there's nothing to bootout. |

One error deserves its own callout: **`Input/output error` on Ventura
and later is almost always a plist that `plutil -lint` accepted but
`plutil -convert` rejects.** The `lint` subcommand is lenient; the
`convert` subcommand re-serializes the file and will fail on things
`lint` ignores (rare but real: mixed tabs in CDATA, certain stray
entities). When `lint` passes but `bootstrap` fails with `5`, always
try:

```bash
plutil -convert xml1 /Users/you/Library/LaunchAgents/com.example.myapp.plist -o /dev/stdout
```

If that command prints an error instead of the XML, fix that error
first.

## Runtime failures

The plist was accepted. `launchd` ran the program. The program is now
not running. This is the most common class of failure.

```bash
# 1. Is it registered? What is its current state?
launchctl list | grep com.example.myapp
# Output is three tab-separated columns: PID, last exit code, label.
#   PID  Status  Label
#   842   0      com.example.myapp     -> alive, PID 842
#   -     0      com.example.myapp     -> not running, last exit clean
#   -     78     com.example.myapp     -> not running, last exit 78 (config error)
#   -     127    com.example.myapp     -> not running, last exit 127 (command not found)
#   -     1      com.example.myapp     -> not running, last exit 1 (generic failure)
```

If you see a PID of `-` with a non-zero exit code, that is your
smoking gun. Two exit codes come up often enough to memorize:

- **`78`** — `EX_CONFIG`. The program started, decided its config was
  invalid, and exited. Check env vars, paths, and any config file the
  script reads on startup.
- **`127`** — shell convention for "command not found". The
  `ProgramArguments[0]` binary was not found, or its shebang points to
  a missing interpreter. Check the absolute path of the first element
  in `ProgramArguments`.

For the full runtime state, including throttle intervals and why
`launchd` thinks the job is in whatever state it's in:

```bash
launchctl print gui/$(id -u)/com.example.myapp
```

The output is dense. Look for:

- `state = ...` — what `launchd` currently thinks the job is doing.
  `not running`, `waiting`, `running`, `exited`, etc.
- `last exit code = N` — the exit code from the most recent run.
- `last exit reason = ...` — a human-readable reason if `launchd`
  killed the job (e.g., throttle, memory pressure).
- `path = ...` — the absolute path to the loaded plist. Useful when
  there are stale copies in multiple locations.
- `program = ...` — the resolved path of the executable.

For the system-wide view — what `launchd` itself logged about this
job — use `log show`. This is the single most underused tool when
debugging `launchd`.

```bash
log show --predicate 'subsystem == "com.apple.xpc.launchd"' \
  --info --last 10m | grep com.example.myapp
```

This surfaces messages like "Service could not initialize: posix_spawn
returned 13" (permission denied on the binary) or "Exited due to
signal: Killed: 9" (OOM or manual kill) that don't appear in
`launchctl list` or your own log file.

If the program runs when you invoke it from a shell but fails under
`launchd`, the difference is almost always one of:

- **`PATH`** — `launchd` starts with a minimal environment. Set
  `PATH` explicitly in `EnvironmentVariables`.
- **Working directory** — without `WorkingDirectory`, cwd is `/`.
- **Shell initialization** — your `~/.zshrc` / `~/.bash_profile` do
  not run. Virtualenv activation, `pyenv`, `nvm`, etc. will not
  work. Invoke the interpreter by absolute path.

## Log visibility

The service is alive (`launchctl list` shows a real PID), but
`~/Library/Logs/<label>.log` is empty, doesn't exist, or hasn't been
touched in a while.

1. **Check the paths in the plist are absolute and writable.** Shell
   expansion does not happen inside plists. `~/Library/Logs/foo.log`
   is a literal filename starting with `~`, not your home directory.
   Use `/Users/you/Library/Logs/foo.log`. Confirm the parent directory
   exists:

   ```bash
   ls -ld ~/Library/Logs
   # Should exist and be writable by you
   ```

2. **Check whether the program is actually producing output.** Run it
   directly from a shell the same way `launchd` does:

   ```bash
   cd /Users/you/apps/myapp
   /Users/you/apps/myapp/venv/bin/python worker.py
   ```

   If this prints nothing, the program itself is silent — the plist
   is fine; your code is the problem.

3. **Rule out stdout buffering.** When stdout is a file instead of a
   TTY, most languages switch from line-buffered to block-buffered. A
   long-lived process will appear "silent" for minutes at a time.

   - Python: pass `-u` to the interpreter (`python3 -u script.py`), or
     set `PYTHONUNBUFFERED=1` in `EnvironmentVariables`.
   - Node.js: `stdout` is line-buffered when piped to a file, usually
     fine. If you still see gaps, call `process.stdout.write` followed
     by an explicit flush, or run with `--unhandled-rejections=strict`
     so errors surface.
   - Shell scripts: add `stdbuf -oL -eL` in front of the inner command,
     or flush explicitly.

4. **Make sure stdout and stderr aren't swapped or mis-pointed.** It is
   easy to set `StandardOutPath` and leave `StandardErrorPath` pointing
   somewhere else from a previous job. Either both to the same file
   (preferred for interleaved output) or to two clearly-named files.

## Respawn loops

`launchctl list | grep <label>` shows a PID that changes every few
seconds. The job is starting, exiting, and being respawned.

Walk this mini-flowchart:

1. **Is `KeepAlive` set as a bare `<true/>`, and does the script exit
   cleanly (`exit 0`) when its work is done?** That is the most common
   cause. A bare `KeepAlive: true` means "always keep alive, including
   after `exit 0`", which turns a one-shot script into a perpetual
   respawner. Switch to `KeepAlive: { SuccessfulExit: false }`. See
   `common-pitfalls.md`.
2. **Does the script daemonize itself — fork into the background and
   let the parent exit?** `launchd` sees the parent exit as "the job
   died" and respawns it, forever. Find the `--foreground` /
   `--no-daemon` flag for the program, or remove the fork logic. See
   `common-pitfalls.md` for the fork-and-exit trap.
3. **Is the script crashing immediately?** Run `launchctl print
   gui/$(id -u)/<label>` and look at `last exit code`. If it's a
   signal or non-zero exit, you have a crash loop, not a clean-exit
   loop. Fix the crash. Your `ThrottleInterval` only controls how
   often `launchd` retries, not whether it will.
4. **Is `ThrottleInterval` too small?** Default is 10 seconds. If your
   program takes longer than that to start and then dies, you can end
   up with multiple attempts stacked. For known-slow starts, bump to
   30 or 60.

If the script should genuinely be long-running and genuinely does not
daemonize, set `KeepAlive: { SuccessfulExit: false }` and a
`ThrottleInterval` of at least 10, then watch `launchctl list` and
`~/Library/Logs/<label>.log` together for one full minute. A real
long-running service will show the same PID throughout.

## Escape hatch: rebuild from scratch

When the state is tangled — stale registrations, lingering disables,
ownership confusion, you edited the file and nothing happened, the
error messages stopped making sense — do not keep poking. Tear down
and rebuild.

```bash
# 1. Tear down any existing registration (ignore errors if not loaded)
launchctl bootout gui/$(id -u) \
  /Users/you/Library/LaunchAgents/com.example.myapp.plist

# 2. If the label ever had "disable" run against it, clear that
launchctl disable gui/$(id -u)/com.example.myapp
launchctl enable  gui/$(id -u)/com.example.myapp

# 3. Validate the plist on disk
plutil -lint /Users/you/Library/LaunchAgents/com.example.myapp.plist

# 4. Bootstrap fresh (absolute path required)
launchctl bootstrap gui/$(id -u) \
  /Users/you/Library/LaunchAgents/com.example.myapp.plist

# 5. Verify
launchctl list | grep com.example.myapp
tail -f ~/Library/Logs/com.example.myapp.log
```

Two reasons this sequence is worth memorizing. First, `bootout` +
`bootstrap` is the only reliable way to make `launchd` re-read a
plist — editing the file in place does nothing until you do this.
Second, the `disable` flag lives outside the plist, so rebuilding the
file without clearing `disable` leaves you stuck with "Service is
disabled" even though you just recreated everything.

## Forensic command reference

Keep this table handy. These are the commands that actually answer
debugging questions.

| Command | What it tells you |
|---|---|
| `launchctl list` | Every job loaded in your user domain: PID, last exit, label. Grep for your label. |
| `launchctl list \| grep <label>` | One-line summary: is the service alive (PID > 0) or exited (PID `-` + exit code). |
| `launchctl print gui/$(id -u)/<label>` | Full runtime state for one job: state, last exit reason, resolved paths, throttle, environment. |
| `launchctl print-disabled gui/$(id -u)` | Every label that has been explicitly disabled in your user domain. Catches "Service is disabled" mysteries. |
| `plutil -lint <path>` | Syntax-check a plist. Run before every `bootstrap`. |
| `plutil -convert xml1 <path> -o /dev/stdout` | Re-serialize the plist. Catches errors `lint` misses; useful on Ventura+. |
| `log show --predicate 'subsystem == "com.apple.xpc.launchd"' --info --last 10m` | System-level `launchd` log for the last 10 minutes. Grep for your label. |
| `log stream --predicate 'subsystem == "com.apple.xpc.launchd"' --info` | Same, but live. Leave running in one terminal while you `bootstrap` in another. |
| `launchctl kickstart -k gui/$(id -u)/<label>` | Hard-restart a job (`-k` kills existing instance, then starts a new one). |
| `launchctl bootout gui/$(id -u) <path>` | Unregister a job from a domain. Pairs with `bootstrap`. |
