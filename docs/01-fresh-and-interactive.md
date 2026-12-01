[← Back to README](../README.md)

# 1. Fresh and interactive

*The receiver is a new session in a visible terminal that you can talk to, not a sub-agent, a compaction or a headless job.*

<img src="../assets/rule-1.png" width="100%" alt="Three panels. In panel 1, a tired white robot sits at a desk behind a towering stack of papers. In panel 2, the robot squashes the whole stack into one crumpled ball, and a red X floats above it. In panel 3, the first robot keeps its stack in the background while a fresh robot walks out of a lit doorway holding a green relay baton.">

An agent has two ways to get a clean context. It can start a sub-agent or compact its history. Neither action creates a new conversation.

A sub-agent runs inside the current session. It receives a task, works, returns one report to its parent and ends. You never talk to it, and its context disappears when it returns. A sub-agent suits a search or a review. It does not suit work you want to steer.

Compaction keeps the same session and replaces its history with a summary the model wrote. The summary keeps what the model judged important at that moment. In a long session, the model often drops the detail you need later.

A handoff opens a separate session from a prompt written for it and keeps that session open for you. The sending session keeps its own history. You can return to either session.

## The rule

The launcher opens a new terminal and starts the destination client there in its normal interactive form, `claude [prompt]` or `codex [PROMPT]`. It never uses `--print`, `exec`, resume or continue flags, and it adds no model or permission flags. A `--client-command-json` array can add a wrapper or a model you chose, and the launcher still appends the prompt as the last argument.

On macOS, the launcher opens Terminal.app on a small `.command` runner that holds only the quoted receiver command. On Linux, the launcher tries `x-terminal-emulator`, `gnome-terminal`, `konsole`, then `xterm`:

```python
if sys.platform == "darwin":
    runner.write_text("#!/bin/sh\nexec " + shlex.join(run_command) + "\n", encoding="utf-8")
    runner.chmod(0o700)
    return ["/usr/bin/open", "-a", "Terminal", str(runner)]
if sys.platform.startswith("linux"):
    for terminal, flags in [("x-terminal-emulator", ["-e"]), ("gnome-terminal", ["--"]), ("konsole", ["-e"]), ("xterm", ["-e"])]:
```

## No headless fallback

The receiver refuses to start unless a terminal provides both stdin and stdout. A launcher that runs the client quietly in the background produces a session nobody can see or answer:

```python
if not sys.stdin.isatty() or not sys.stdout.isatty():
    raise ValueError("receiver requires an interactive terminal; no headless fallback is permitted")
```

## A new terminal, not a nested call

Claude Code sets `CLAUDECODE` in the shells it starts. The receiver removes that variable before it starts a Claude Code destination because the new session does not run inside the sender's tool stream. The receiver leaves every other environment value unchanged, including the user's normal CLI authentication.

---

[Next →](02-the-prompt-carries-the-task.md) (2. The prompt carries the task)
