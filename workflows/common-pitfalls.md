# Common pitfalls

**Load when:** the standard flow is hitting friction — services respawning, logs missing, plist edits that don't take effect, or any other unexpected behavior after a workflow seemed to succeed.

Five real failure modes that account for the large majority of
"launchd doesn't work" reports. Each one has a characteristic symptom,
a root cause, a fix, and a verification step. If you think your
service is broken in a way not listed here, read
`debugging-failed-agents.md` — but check these first.

## Pitfall 1 — The fork-and-exit trap

**Symptom.** The service respawns every few seconds. `launchctl list`
shows the PID changing every time you check, or shows `-` (the
process exited) alternating with a new PID. The log file shows the
full startup banner repeated over and over. CPU may climb if the
respawn loop is tight.

**Why it happens.** The script daemonizes itself — forks into the
background and detaches from its parent. From `launchd`'s point of
view, the PID it started just exited, so it respawns. The fork then
exits, and `launchd` respawns again. Forever.

Common culprits:

- Python scripts using the `daemonize` / `python-daemon` library.
- `gunicorn --daemon` (should be `gunicorn` without the flag).
- `celery multi start` (should be `celery worker` in foreground).
- Shell scripts using `nohup <cmd> & disown` or trailing `&`.
- Node scripts using `pm2 start` from inside the entrypoint.

**Fix.** Find the foreground flag for whatever you are running and
use that instead.

```xml
<!-- WRONG: gunicorn detaches itself -->
<key>ProgramArguments</key>
<array>
  <string>/usr/local/bin/gunicorn</string>
  <string>--daemon</string>
  <string>app:app</string>
</array>

<!-- RIGHT: gunicorn runs in the foreground, launchd manages the process -->
<key>ProgramArguments</key>
<array>
  <string>/usr/local/bin/gunicorn</string>
  <string>--workers</string>
  <string>1</string>
  <string>app:app</string>
</array>
```

For shell scripts, replace the process instead of backgrounding it:

```bash
# WRONG
nohup /usr/local/bin/myservice > /tmp/out.log 2>&1 &
disown

# RIGHT
exec /usr/local/bin/myservice
```

**How to verify.** Run this and watch for 30 seconds:

```bash
ps -ef | grep com.example.myapp
```

The PID should be **stable** — the same number across checks. If it
keeps changing, you are still fork-and-exiting.

Cross-check with `launchctl`:

```console
$ launchctl list | grep com.example.myapp
12345   0   com.example.myapp
```

A steady PID > 0 with status `0` means `launchd` is holding a real
process. A PID that keeps rolling over means you haven't fixed it yet.

## Pitfall 2 — `KeepAlive: true` on a completing script

**Symptom.** The script appears to work — it does its job, writes
output, exits cleanly. But the system log shows the service starting
over and over, and `launchctl list` shows the PID flickering between
a real number and `-`. Unlike Pitfall 1, there is no CPU burn or
obvious pathology; each run completes normally.

**Why it happens.** `KeepAlive: true` means "always keep this alive",
not "restart if it crashes". `launchd` treats `exit 0` as "the job
terminated and should come back", so it starts a new instance
immediately. For a script that finishes its work in a few seconds,
this is a respawn loop with successful runs.

**Fix.** Choose the right semantics:

- If the work is periodic, switch to `StartInterval` or
  `StartCalendarInterval` and drop `KeepAlive` entirely:

  ```xml
  <key>StartInterval</key>
  <integer>300</integer>
  ```

- If the work is a one-shot and should only run when the script
  crashes, use `SuccessfulExit: false`:

  ```xml
  <key>KeepAlive</key>
  <dict>
    <key>SuccessfulExit</key>
    <false/>
  </dict>
  ```

- If the script really is a long-running daemon that should never
  exit, keep `KeepAlive: true` — but fix the script so it blocks
  instead of returning.

**How to verify.** For a one-shot script that exits 0, after the fix
you should see:

```console
$ launchctl list | grep com.example.myapp
-       0   com.example.myapp
```

PID `-` means "not currently running", status `0` means "last run
succeeded". The service should **not** come back until its next
scheduled fire (for `StartInterval` / `StartCalendarInterval`) or
until it legitimately crashes.

## Pitfall 3 — Logs going to `/tmp`

**Symptom.** "The service works, I saw it run — but I can't find any
logs after a reboot." Or: "The log file is there this morning but was
there yesterday too, and I can't tell which run is which."

**Why it happens.** `/tmp` on macOS is cleaned aggressively. Files
older than ~3 days are reaped, and the directory is effectively empty
after reboot on many configurations. Any plist that writes to
`/tmp/myapp.log` is a debugging time bomb — the logs exist just long
enough to miss the incident you're trying to debug.

```xml
<!-- WRONG: logs vanish on reboot -->
<key>StandardOutPath</key>
<string>/tmp/com.example.myapp.log</string>
<key>StandardErrorPath</key>
<string>/tmp/com.example.myapp.err</string>
```

**Fix.** Use `~/Library/Logs/` for LaunchAgents. It persists, it's
where macOS's own Console.app looks by default, and it survives
reboots. Supply the absolute path — `launchd` does not expand `~`.

```xml
<!-- RIGHT: persistent, discoverable -->
<key>StandardOutPath</key>
<string>/Users/me/Library/Logs/com.example.myapp.log</string>
<key>StandardErrorPath</key>
<string>/Users/me/Library/Logs/com.example.myapp.log</string>
```

Using the same path for stdout and stderr interleaves them in one
file, which is usually what you want for a single service.

**How to verify.** After a reboot:

```bash
ls -la ~/Library/Logs/com.example.myapp.log
```

File should still be there, with a modification time from before the
reboot (or after, if the service has fired since boot). Compare with
`/tmp`, which will be empty.

## Pitfall 4 — Python stdout buffering

**Symptom.** The Python agent is configured correctly — `launchctl
list` shows it running with a healthy PID, `StandardOutPath` points
at a real file — but `tail -f` on that file produces nothing. Later,
when the process exits, the log suddenly fills up all at once. Or
stays empty entirely for short-lived scripts.

**Why it happens.** Python buffers stdout aggressively when it is not
connected to a terminal. `launchd` redirects stdout to a file, which
Python sees as "not a TTY", so it switches to block-buffered mode —
typically 4 KB or 8 KB. Nothing is written to disk until the buffer
fills or the process exits.

**Fix.** Two equivalent ways; pick one.

**Option A — run Python with `-u` (unbuffered):**

```xml
<key>ProgramArguments</key>
<array>
  <string>/usr/local/bin/python3</string>
  <string>-u</string>
  <string>/Users/me/bin/myservice.py</string>
</array>
```

**Option B — set `PYTHONUNBUFFERED`:**

```xml
<key>ProgramArguments</key>
<array>
  <string>/usr/local/bin/python3</string>
  <string>/Users/me/bin/myservice.py</string>
</array>
<key>EnvironmentVariables</key>
<dict>
  <key>PYTHONUNBUFFERED</key>
  <string>1</string>
</dict>
```

Both produce the same effect. `-u` is more explicit; the env var is
convenient if the plist wraps a script you don't control. Do not use
both — one is enough.

This same buffering issue exists, less severely, in other languages.
Node's `console.log` is unbuffered when writing to a pipe but not
always when writing to a file. Shell scripts using `echo` are usually
fine; scripts piping through `awk`, `sed`, or `grep` may need
`stdbuf -oL` to force line-buffering.

**How to verify.** With the service running:

```bash
tail -f ~/Library/Logs/com.example.myapp.log
```

You should see output appear in real time as the script runs, not
after it exits.

## Pitfall 5 — Editing the plist without bootout/bootstrap

**Symptom.** "I added `StartInterval` but it's not firing." Or: "I
changed the log path but logs are still going to the old file." Or:
"I fixed the ProgramArguments but the old broken command keeps
running."

**Why it happens.** `launchd` reads the plist at bootstrap time and
holds the parsed configuration in memory. Editing the file on disk
does **not** reload the service. `launchctl load -w` and `unload` are
legacy commands; the modern pair is `bootout` + `bootstrap`, and you
must run both.

**Fix.**

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.example.myapp.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.myapp.plist
```

Always use the absolute path on `bootstrap`. Shell expansion like
`~/Library/...` will sometimes fail with cryptic errors depending on
how the command is invoked. Write the full path.

If `bootout` complains that the service isn't loaded, skip straight
to `bootstrap`. If `bootstrap` complains that it's already loaded,
run `bootout` first. Run both in sequence and both errors go away.

For LaunchDaemons, substitute `system` for `gui/<uid>`:

```bash
sudo launchctl bootout system /Library/LaunchDaemons/com.example.myapp.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.example.myapp.plist
```

**How to verify.**

```bash
launchctl list | grep com.example.myapp
```

After `bootstrap`, the PID should be different from the one you saw
before `bootout`. If the PID is the same, the reload didn't happen —
which usually means a typo in the label or a path that doesn't point
at the plist you think it does.

## Cross-cutting rule

Every one of these five failures is visible in either `launchctl list`
or `tail -f ~/Library/Logs/<label>.log`. If both look healthy, the
service is healthy.
