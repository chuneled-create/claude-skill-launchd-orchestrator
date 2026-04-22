# migrate-supervisord-config

A concrete before/after for a `supervisord` setup with two programs
and a group, showing the exact `supervisord.conf` block that you
delete and the exact plists that replace it. The full playbook lives
in `../workflows/migrate-from-supervisord.md`; this document is the
worked example.

## Starting state

A single `supervisord.conf` managing two Python services under one
group. This is a realistic pattern: a webhook receiver and a queue
worker that the team starts and stops together via
`supervisorctl start webhooks:*`.

```ini
; /etc/supervisord.conf (excerpt)

[program:webhook-worker]
command=/Users/you/apps/webhooks/venv/bin/python -u worker.py
directory=/Users/you/apps/webhooks
autostart=true
autorestart=true
startsecs=5
startretries=3
stdout_logfile=/var/log/webhook-worker.out.log
stderr_logfile=/var/log/webhook-worker.err.log
environment=WEBHOOK_PORT="8080",LOG_LEVEL="info"
user=you

[program:queue-consumer]
command=/Users/you/apps/webhooks/venv/bin/python -u consumer.py
directory=/Users/you/apps/webhooks
autostart=true
autorestart=true
startsecs=5
startretries=3
stdout_logfile=/var/log/queue-consumer.out.log
stderr_logfile=/var/log/queue-consumer.err.log
environment=QUEUE_NAME="jobs",LOG_LEVEL="info"
user=you

[group:webhooks]
programs=webhook-worker,queue-consumer
```

## Field-by-field mapping

The full reference table is in
`../workflows/migrate-from-supervisord.md`. The subset you need for
this example:

| `supervisord` field | `launchd` plist key | Notes for this example |
|---|---|---|
| `[program:webhook-worker]` | `Label = com.example.webhook-worker` | One label per supervisord program. |
| `command=/.../python -u worker.py` | `ProgramArguments` array | Split on whitespace; `launchd` does not run a shell. |
| `directory=/Users/you/apps/webhooks` | `WorkingDirectory` | Same path, different key name. |
| `autostart=true` | `RunAtLoad: true` | Fires once at load (= login for a user agent). |
| `autorestart=true` | `KeepAlive: { SuccessfulExit: false }` | "Restart on crash, not on clean exit." |
| `startsecs=5` | No analogue | `launchd` uses `ThrottleInterval` (default 10s) as the respawn gap. |
| `startretries=3` | No analogue | `launchd` retries forever with throttle; see workflow for the nuance. |
| `stdout_logfile=/var/log/...` | `StandardOutPath` | Move under `~/Library/Logs/<label>.log`. |
| `stderr_logfile=/var/log/...` | `StandardErrorPath` | Point both at the same file for interleaved output. |
| `environment=KEY="val",...` | `EnvironmentVariables` dict | One `<key>/<string>` pair per variable. |
| `user=you` | (nothing — implicit) | LaunchAgents in `~/Library/LaunchAgents/` already run as the owning user. `UserName` is a LaunchDaemon key. |
| `[group:webhooks]` | No analogue | Groups do not exist in `launchd`. Migrate each program individually. |

## Resulting plists

### `~/Library/LaunchAgents/com.example.webhook-worker.plist`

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
        <string>/Users/you/apps/webhooks/venv/bin/python</string>
        <string>-u</string>
        <string>worker.py</string>
    </array>

    <key>WorkingDirectory</key>
    <string>/Users/you/apps/webhooks</string>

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

### `~/Library/LaunchAgents/com.example.queue-consumer.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.queue-consumer</string>

    <key>ProgramArguments</key>
    <array>
        <string>/Users/you/apps/webhooks/venv/bin/python</string>
        <string>-u</string>
        <string>consumer.py</string>
    </array>

    <key>WorkingDirectory</key>
    <string>/Users/you/apps/webhooks</string>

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
    <string>/Users/you/Library/Logs/com.example.queue-consumer.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/you/Library/Logs/com.example.queue-consumer.log</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>QUEUE_NAME</key>
        <string>jobs</string>
        <key>LOG_LEVEL</key>
        <string>info</string>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin</string>
    </dict>
</dict>
</plist>
```

The `[group:webhooks]` from the original config disappears. If you
still want a "start both together" shortcut, write a tiny shell
alias:

```bash
# ~/.zshrc or wherever you keep shell aliases
alias webhooks-up='launchctl kickstart -k gui/$(id -u)/com.example.webhook-worker && \
                  launchctl kickstart -k gui/$(id -u)/com.example.queue-consumer'
alias webhooks-down='launchctl bootout gui/$(id -u) \
                     /Users/you/Library/LaunchAgents/com.example.webhook-worker.plist ; \
                     launchctl bootout gui/$(id -u) \
                     /Users/you/Library/LaunchAgents/com.example.queue-consumer.plist'
```

## Cutover commands

Migrate one program at a time. The group membership is irrelevant —
the two programs are independent in `launchd`.

```bash
# === Program 1: webhook-worker ===

# 1. Stop under supervisord
supervisorctl stop webhook-worker
ps -ef | grep worker.py                       # confirm no orphan

# 2. Unregister from supervisord
supervisorctl remove webhook-worker

# 3. Validate the new plist
plutil -lint ~/Library/LaunchAgents/com.example.webhook-worker.plist

# 4. Bootstrap (absolute path is required)
launchctl bootstrap gui/$(id -u) \
  /Users/you/Library/LaunchAgents/com.example.webhook-worker.plist

# 5. Verify it is alive
launchctl list | grep com.example.webhook-worker
# PID > 0 = running; "-" with exit 0 = exited clean; "-" with non-zero = crash

# 6. Watch the log
tail -f ~/Library/Logs/com.example.webhook-worker.log
# Press Ctrl+C to exit when satisfied with the output.


# === Program 2: queue-consumer ===

supervisorctl stop queue-consumer
ps -ef | grep consumer.py

supervisorctl remove queue-consumer

plutil -lint ~/Library/LaunchAgents/com.example.queue-consumer.plist

launchctl bootstrap gui/$(id -u) \
  /Users/you/Library/LaunchAgents/com.example.queue-consumer.plist

launchctl list | grep com.example.queue-consumer
tail -f ~/Library/Logs/com.example.queue-consumer.log
# Press Ctrl+C to exit when satisfied with the output.


# === Group cleanup ===
# supervisord will complain that [group:webhooks] references programs
# it no longer knows about. Remove the group block from supervisord.conf
# or run:
supervisorctl reread
supervisorctl update
```

If anything goes wrong, `bootout` the plist and re-add the program
under `supervisord`:

```bash
launchctl bootout gui/$(id -u) \
  /Users/you/Library/LaunchAgents/com.example.webhook-worker.plist
supervisorctl reread
supervisorctl add webhook-worker
supervisorctl start webhook-worker
```

Then fix the plist and retry. See
`../workflows/debugging-failed-agents.md` if `bootstrap` itself is
failing.

## Post-cutover verification

After both programs are running under `launchd`, verify state with
one commands pass:

```bash
# Both labels should appear with PID > 0 and last exit 0
launchctl list | grep com.example

# Both log files should be actively receiving output
ls -la ~/Library/Logs/com.example.*.log

# No stale supervisord processes
supervisorctl status webhooks:*               # should say "not found"
ps -ef | grep worker.py                       # one PID, running under launchd
ps -ef | grep consumer.py                     # one PID, running under launchd
```

If `launchctl list` shows both labels with PIDs that stay constant
over 30 seconds, and the log files keep receiving output, the
migration is done for these two programs. Repeat for the next
program. Once the `supervisord` config is empty, follow the
"Retiring supervisord itself" section in
`../workflows/migrate-from-supervisord.md`.
