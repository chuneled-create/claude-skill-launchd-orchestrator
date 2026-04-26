# create-an-agent

**Load when:** the user is building a new user LaunchAgent from scratch — script already runs correctly in the foreground, plist not yet written.

Step-by-step guide to creating a new user LaunchAgent from scratch.

**Prerequisite**: you already have a script that runs correctly in the
foreground from a terminal. If your script daemonizes itself (forks to
background, detaches stdout/stderr, writes a PID file), stop and fix
that first — see principle 2 in `SKILL.md` and the fork-and-exit
section in `common-pitfalls.md`. This workflow assumes a foreground
script.

## Step 1: Pick a reverse-DNS label

The label is the job's unique identifier. Format:

```
com.<org>.<name>
```

Rules:

- Reverse-DNS notation. `com.example.myapp`, not `myapp`.
- Lowercase. ASCII letters, digits, dots, hyphens.
- Unique within the domain. No two jobs in `gui/<uid>` can share a
  label.
- Must match the filename: label `com.example.myapp` →
  `com.example.myapp.plist`.

If you control a domain, use it (`com.yourcompany.fetcher`). If you
don't, `com.example.<something>` or `local.<you>.<something>` is fine
for personal machines. Avoid `com.apple.*` — that space is reserved.

For the rest of this workflow: `com.example.myapp`.

## Step 2: Write the plist

This template respects all five non-negotiable principles from
`SKILL.md`:

1. It will pass `plutil -lint`.
2. It assumes your program runs in the foreground (`run.sh` uses
   `exec`).
3. `KeepAlive` is a dict with `SuccessfulExit: false`, so `launchd`
   restarts on crash but not on clean exit.
4. Logs go to `~/Library/Logs/com.example.myapp.log`.
5. Verification with `launchctl list` in step 6.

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

    <key>WorkingDirectory</key>
    <string>/Users/you/apps/myapp</string>

    <key>StandardOutPath</key>
    <string>/Users/you/Library/Logs/com.example.myapp.log</string>

    <key>StandardErrorPath</key>
    <string>/Users/you/Library/Logs/com.example.myapp.log</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin</string>
    </dict>
</dict>
</plist>
```

Replace `/Users/you/...` with your real home path. Do not use `~` —
`launchd` does not expand it.

Companion script (`/Users/you/apps/myapp/run.sh`):

```bash
#!/bin/bash
cd /Users/you/apps/myapp
exec /usr/local/bin/python3 -u main.py
```

`exec` replaces the shell with the Python process, so `launchd`
supervises Python directly. `-u` disables Python output buffering so
log lines appear immediately instead of at interpreter shutdown.

Make the script executable:

```bash
chmod +x /Users/you/apps/myapp/run.sh
```

## Step 3: Place the plist

```bash
mv com.example.myapp.plist ~/Library/LaunchAgents/com.example.myapp.plist
```

The filename must equal the `Label` value with `.plist` appended.
Ownership should be your user; permissions `644` are fine:

```bash
chmod 644 ~/Library/LaunchAgents/com.example.myapp.plist
```

## Step 4: Lint the plist

```bash
plutil -lint ~/Library/LaunchAgents/com.example.myapp.plist
```

Expected output:

```console
/Users/you/Library/LaunchAgents/com.example.myapp.plist: OK
```

If it does not print `OK`, do not proceed. `plutil` will point at the
line number of the syntax error. A plist that fails linting can still
be bootstrapped on some macOS versions — it just won't work, and the
failure mode is opaque. Principle 1 exists because of this.

## Step 5: Bootstrap the job

```bash
launchctl bootstrap gui/$(id -u) /Users/you/Library/LaunchAgents/com.example.myapp.plist
```

**Pass the absolute path.** `launchctl bootstrap` does not understand
shell expansions: `~/Library/...` will fail, and the error (`Input/output
error`, `No such file or directory`, or occasionally a silent no-op
depending on macOS version) does not tell you the cause is the tilde.
Either type the full `/Users/you/...` path or wrap `$HOME`:

```bash
launchctl bootstrap gui/$(id -u) "$HOME/Library/LaunchAgents/com.example.myapp.plist"
```

`$HOME` is expanded by the shell before `launchctl` sees it, so this
form works.

On success, `bootstrap` prints nothing. Silence is good.

## Step 6: Verify the job is alive

```bash
launchctl list | grep com.example.myapp
```

Three possible output shapes:

```console
12345   0       com.example.myapp
```

PID is `12345`, exit status `0`. The process is **running**. This is
what you want.

```console
-       0       com.example.myapp
```

PID is `-` (no process), last exit status `0`. The job has **exited
cleanly** and is not currently running. For a long-running service
this is usually wrong — likely a fork-and-exit. For a one-shot script
with `RunAtLoad` and no `KeepAlive`, this is correct.

```console
-       78      com.example.myapp
```

PID is `-`, last exit status is non-zero (here `78`). The job
**crashed** on its last run. Look at the log. If `KeepAlive` is set,
`launchd` will keep respawning it subject to `ThrottleInterval`
(default 10 seconds), so you will see this status cycle.

If `grep` returns nothing, the job was never bootstrapped — likely the
path was wrong or the plist had an error `plutil` missed. See
`debugging-failed-agents.md`.

## Step 7: Tail the log

```bash
tail -f ~/Library/Logs/com.example.myapp.log
```

Watch real output from the first real invocation. This is where most
"the plist is fine but the service doesn't work" bugs surface: missing
`PATH` entries, missing Python packages (wrong interpreter), a
`WorkingDirectory` that doesn't contain the expected files, an
env var present in your terminal but not in `launchd`'s environment.

Empty log + PID `-` + non-zero exit status usually means the process
died before producing output. That's almost always a `PATH` or
interpreter issue. Add an absolute path to the executable in `run.sh`.

Empty log + PID `>0` usually means buffered output. Add `-u` for
Python, or flush explicitly, or run `unbuffer` in front of the
command.

## Step 8: Editing the plist

**Editing the file in place does not reload the job.** `launchd`
loaded the plist into memory at bootstrap time. File edits after that
are ignored until you bootout and bootstrap again.

The correct cycle:

```bash
launchctl bootout gui/$(id -u) /Users/you/Library/LaunchAgents/com.example.myapp.plist

# edit the plist
vim ~/Library/LaunchAgents/com.example.myapp.plist
plutil -lint ~/Library/LaunchAgents/com.example.myapp.plist

launchctl bootstrap gui/$(id -u) /Users/you/Library/LaunchAgents/com.example.myapp.plist
launchctl list | grep com.example.myapp
```

Always re-lint after editing. Always re-verify with `launchctl list`
after re-bootstrapping. This is principle 5.

If your change only affects the program (script, Python code,
dependencies), you don't need bootout/bootstrap — just restart the
running process:

```bash
launchctl kickstart -k gui/$(id -u)/com.example.myapp
```

The `-k` flag sends `SIGTERM` to the current instance first, then
starts a fresh one.

## Troubleshooting — first bootstrap

Three failures account for most first-time `bootstrap` errors.

**1. Plist syntax error**

- **Symptom**: `launchctl bootstrap` prints `Bootstrap failed: 5:
  Input/output error` or similar, and `launchctl list | grep
  <label>` returns nothing.
- **Fix**: run `plutil -lint <absolute-path>`. Fix the line it reports.
  Bootstrap again. Principle 1 would have caught this one step
  earlier.

**2. Relative path or tilde in the `bootstrap` command**

- **Symptom**: `Bootstrap failed: 5: Input/output error` or `No such
  file or directory` even though the file clearly exists.
- **Fix**: use the full `/Users/you/Library/LaunchAgents/<label>.plist`
  path, or `"$HOME/Library/LaunchAgents/<label>.plist"`. Never `~`.

**3. Script is not executable**

- **Symptom**: job bootstraps, `launchctl list` shows PID `-` with
  exit status `126` or `127`, log is empty.
- **Fix**: `chmod +x /Users/you/apps/myapp/run.sh`. Verify with `ls
  -l`. The execute bit must be set for the user `launchd` is running
  the job as.

For anything beyond these three — respawn loops, "Service is
disabled", SIP / TCC permission errors, logs that stay empty after a
PID appears — go to `debugging-failed-agents.md`.
