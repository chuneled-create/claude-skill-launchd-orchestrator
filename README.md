# launchd-orchestrator

A Claude Code skill for building, scheduling, and debugging macOS
background services with `launchd`.

Battle-tested on 62 `LaunchAgent`s running continuously in a production
automation system, including a full retirement of a supervisord layer
that was duplicating work `launchd` was already doing natively.

## What this is

`launchd` is the right tool for background services on macOS, and a
confusing one. Most pain points come from a handful of recurring
traps: the fork-and-exit, the `KeepAlive` misuse, logs that vanish
into `/tmp`, plists that pass `plutil` but fail on `bootstrap`.

This skill gives Claude Code the playbook for all of them: what a
correct plist looks like, which scheduling pattern to pick, where to
put logs, and how to migrate off supervisord when you realize
`launchd` was already doing the job.

## Install

Copy the skill into your Claude Code skills directory:

```bash
git clone https://github.com/chuneled-create/claude-skill-launchd-orchestrator.git \
  ~/.claude/skills/launchd-orchestrator
```

Restart Claude Code (or start a new session). The skill is then
auto-discovered.

## Usage

The skill activates automatically when you mention `launchd` work in
natural language. Example prompts:

```
I have a Python script that polls an API every 5 minutes. I want it
to run automatically on my Mac at login and survive restarts. How
do I set it up?
```

```
My LaunchAgent shows up in `launchctl list` but the PID keeps
changing every few seconds and the log file is empty. I've been
staring at the plist for an hour.
```

```
We have ~20 Python services running under supervisord on a Mac
mini. I want to retire supervisord and use macOS native tooling.
What's the cutover plan?
```

When triggered, Claude will load the specific workflow that matches
your situation and walk you through the steps — write the script,
write the plist, lint, bootstrap, verify, debug. Each workflow has a
"Load when" line so Claude pulls only the one that fits the symptom
or task in front of you.

## When it activates

Claude Code loads this skill when the conversation mentions any of:

- `LaunchAgent`, `LaunchDaemon`, "macOS service", "background service
  on Mac"
- A plist that is "not loading", "not starting", or respawning forever
- A Python or Node script that "doesn't stay alive"
- `launchctl bootstrap` / `bootout` / `enable` errors
- Replacing `cron` on macOS, or migrating `supervisord` / `pm2` /
  `systemd`-style setups to `launchd`

## What it covers

- Plist anatomy and the three directory locations (`~/Library/LaunchAgents`,
  `/Library/LaunchAgents`, `/Library/LaunchDaemons`)
- Five scheduling patterns: `KeepAlive`, `StartInterval`,
  `StartCalendarInterval`, `RunAtLoad`, and combinations
- The fork-and-exit trap and how to avoid it for Python, Node, and
  shell scripts
- Log placement that survives reboots and is actually findable six
  months later
- Full migration path from `supervisord` to native `launchd`
- Forensic debugging when `launchctl` returns opaque errors

## Layout

```
.
├── SKILL.md                        # entry point, loaded by Claude Code
├── workflows/
│   ├── basics-and-anatomy.md       # LaunchAgent vs Daemon, plist anatomy
│   ├── create-an-agent.md          # step-by-step new service
│   ├── schedule-patterns.md        # KeepAlive / StartInterval / etc.
│   ├── migrate-from-supervisord.md # supervisord → plist mapping
│   ├── debugging-failed-agents.md  # forensic commands + decision tree
│   └── common-pitfalls.md          # five real pitfalls with fixes
└── examples/
    ├── python-keepalive-agent.plist
    ├── cron-replacement-agent.plist
    └── migrate-supervisord-config.md
```

## Scope (v1)

- User-level `LaunchAgent`s (most common case)
- Foreground and scheduled Python / Node / shell scripts
- Migration from `supervisord`
- The five scheduling patterns above
- Debugging: start failures, respawn loops, empty logs

## Roadmap (v2)

- `LaunchDaemon`s (system-wide, root-level)
- `WatchPaths` for file-system-triggered runs
- `Sockets` for `launchd`-activated network services
- IPC patterns between `LaunchAgent`s
- Migration from `cron`, `pm2`, and process-managers without native
  respawn

## Contributing

Issues and PRs welcome. Useful contributions:

- A new workflow for a `launchd` topic not yet covered (e.g.
  `WatchPaths` for file-system triggered runs, `Sockets` for
  launchd-activated network services, IPC patterns between agents)
- A real-world pitfall with the symptom + root cause + fix that
  others would benefit from — masked reproduction steps preferred
- Additional `examples/` (sample plists for new scheduling patterns,
  migration walkthroughs from `cron`, `pm2`, `systemd`-managed
  setups)
- Translations of the workflows to other languages

Open an issue first if you want to discuss the shape of a workflow
before writing it.

## License

MIT — see [`LICENSE`](./LICENSE).
