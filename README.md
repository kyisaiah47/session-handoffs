<div align="center">

<img src="assets/banner.png" width="100%" alt="session-handoffs: hand work to a fresh session. A grey clay hand holds out a green relay baton to a white robot stepping out of a lit doorway.">

[![Works with Claude Code · Codex](https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex-111111)](#quickstart)
[![License: source-available](https://img.shields.io/badge/license-source--available-lightgrey)](LICENSE)

</div>

> **session handoff** *noun*
> A coding agent writes the task into a self-contained prompt and opens one fresh, interactive session of Claude Code or Codex in a new terminal to finish it. The sending session stops working on that task. The same handoff can never open a second session.
>
> *The receiver starts a new conversation instead of receiving a summary of the old one.*

The idea comes from the relay race and the shift-change handover. The person leaving writes down what the next person needs, hands it over once, and stops. Session handoffs is a sibling of [permission-slips](https://github.com/kyisaiah47/permission-slips) and [commit-on-exit](https://github.com/kyisaiah47/commit-on-exit).

## The problem

A different conversation is sometimes the right next step. A long session can pile up enough history that compaction would throw away the parts that matter. An unrelated question can come up in the middle of a task. Codex is better placed to finish what Claude Code started, or the other way round.

A sub-agent is the wrong tool for this. It runs inside the current session, reports back to it, and ends. You cannot talk to it. Compaction is the wrong tool too. It keeps the same session and replaces its history with a summary the model wrote for itself.

Opening a new terminal by hand works, but you have to write the whole task out again. When an agent opens the session for you, a retried tool call or a confused receiver can open a second session, and two agents can end up doing the same work.

**How do you move a task into a fresh interactive session, on either agent, exactly once?**

## How it works

<img src="assets/how-it-works.png" width="100%" alt="Three panels. In panel 1, a white robot sits at a desk behind a tall wobbly stack of papers and holds up a green relay baton it has prepared. In panel 2, the robot hands the green baton through a lit doorway to a second robot. In panel 3, the second robot works at a clean desk with the baton, and a second doorway beside it stays shut under a red X.">

You invoke one of the four skills and name the task. The sending agent writes a prompt file with the objective, absolute paths, completed work, constraints, next action and how to verify it. A small Python launcher reserves an operation ID, opens a new visible terminal, and starts the destination client there with the prompt as its first message. The receiver marks the prompt as a handoff so it does the work instead of handing it on again. Every step is written to a private receipt.

| Skill | Send from | Continue in |
|---|---|---|
| `claude-to-claude` | Claude Code | Claude Code |
| `claude-to-codex` | Claude Code | Codex |
| `codex-to-codex` | Codex | Codex |
| `codex-to-claude` | Codex | Claude Code |

```mermaid
sequenceDiagram
    actor Human
    participant Sender as Sending agent
    participant Launch as handoff.py launch
    participant Term as New terminal
    participant Run as handoff.py run
    participant Dest as Fresh claude / codex

    Human->>Sender: /claude-to-codex finish the pagination change
    Sender->>Sender: write self-contained prompt file
    Sender->>Launch: --from claude --to codex --id pagination-1
    Launch->>Launch: reserve pagination-1.json (exclusive create)
    Launch->>Term: open Terminal.app / x-terminal-emulator
    Launch-->>Sender: receipt: terminal-requested
    Term->>Run: run receipt
    Run->>Run: require a TTY, claim pagination-1.started
    Run->>Dest: codex "[SESSION HANDOFF — RECEIVER] ..."
    Sender->>Launch: same --id again (retry)
    Launch-->>Sender: already reserved, launched: false
    Sender->>Human: handed off; stops work on the task
```

## The four rules

The pattern has four rules. Each rule has a page with its reasoning and the code that enforces it.

| # | Rule | One line |
|---|------|----------|
| 1 | [Fresh and interactive](docs/01-fresh-and-interactive.md) | The receiver is a new session in a visible terminal that you can talk to, not a sub-agent, a compaction or a headless job. |
| 2 | [The prompt carries the task](docs/02-the-prompt-carries-the-task.md) | The receiver inherits only the prompt from the sender. The prompt contains everything the receiver needs and no secrets. |
| 3 | [One ID, one session](docs/03-one-id-one-session.md) | An operation ID can open at most one terminal and start at most one client, and the receipt never claims more than it saw. |
| 4 | [Only you start one](docs/04-only-you-start-one.md) | A handoff starts only when you invoke it, and a receiver never hands the task on by itself. |

## Quickstart

Install the plugin in Claude Code:

```text
/plugin marketplace add kyisaiah47/session-handoffs
/plugin install session-handoffs@session-handoffs-marketplace
```

Install it in Codex:

```sh
codex plugin marketplace add kyisaiah47/session-handoffs
codex plugin add session-handoffs@session-handoffs-marketplace
```

Start a new session, then invoke the direction you want and name the task. In Claude Code:

```text
/session-handoffs:claude-to-codex Finish the pagination change in the current worktree. Include the tests already run and preserve the unrelated settings edit.
/session-handoffs:claude-to-claude Open a separate session to plan the billing migration; this one stays on the bug.
```

In Codex:

```text
Use $codex-to-claude to continue the current bug fix in Claude Code. Include the failing reproduction, completed edits, and the remaining acceptance checks.
```

The destination CLI must already be installed and signed in. The launcher uses the `claude` or `codex` executable on PATH and adds no model, resume or permission flags.

### Install single skills

Each `skills/<name>/` folder is self-contained: `SKILL.md`, `scripts/handoff.py`, `references/workflow.md`, the license and Codex metadata. The [skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) (Node.js 22.20 or later) can install selected folders. Add `-g` for a global install:

```sh
# The two skills sent from Claude Code
npx skills add kyisaiah47/session-handoffs --skill claude-to-claude --skill claude-to-codex -a claude-code

# The two skills sent from Codex
npx skills add kyisaiah47/session-handoffs --skill codex-to-codex --skill codex-to-claude -a codex
```

For a manual install, copy one complete `skills/<name>/` folder into the agent's skills directory. Do not copy only `SKILL.md`. Standalone Claude skills are invoked as `/claude-to-codex` and `/claude-to-claude`. The `/session-handoffs:` prefix applies only to plugin installs.

## Requirements

- The requirements are Python 3.9 or newer and an installed and authenticated destination CLI.
- The supported environments are macOS with Terminal.app or Linux with `x-terminal-emulator`, `gnome-terminal`, `konsole` or `xterm`. You can pass any other terminal as a JSON argument array with `--terminal-command-json`. Windows has no built-in adapter.
- The launcher requires a local interactive desktop. Web-only and headless hosts cannot open a visible terminal.

## What it isn't

- **A sub-agent.** A sub-agent works inside your session and reports back. A handoff opens a separate session that you talk to directly.
- **Compaction.** Compaction keeps the session and summarises its history. A handoff starts a new conversation from a prompt the sender wrote for a reader who knows nothing.
- **A session clone.** The sender's conversation, credentials, model choice, project trust and permissions are not copied. The receiver uses its own CLI configuration.

## Limits

- The prompt is passed as a command-line argument, so the operating system's process list and the destination's normal history can show it. Keep secrets out of it.
- A receipt that says `client-starting` or `client-exited` proves that a process ran, not that the model accepted the task or finished it. Read the terminal before you report a handoff as active.
- Authentication prompts, trust dialogs and platform restrictions in the destination can still need you.
- The tests use a stub client and a stub terminal. Terminal.app and Linux desktop launches need a live check in your own environment.

## Testing

```sh
python3 scripts/sync_skills.py --check
python3 -m unittest discover -s tests -v
claude plugin validate --strict .
```

The tests run the launcher with a stub client and a stub terminal that gives the receiver a real PTY. They cover all four directions, exact prompt and working-directory delivery, duplicate IDs, concurrent launches, a reopened receiver, the receiver loop guard, terminal and client failures, input validation, the private state directory, the Linux terminal order and status redaction. They also copy each skill folder somewhere isolated and run its own bundled launcher. They need only Python 3.9 or newer.

## Maintaining the shared launcher

Edit the canonical `scripts/handoff.py`, `references/workflow.md` or root `LICENSE`, then copy them into every skill folder:

```sh
python3 scripts/sync_skills.py
python3 scripts/sync_skills.py --check
```

Do not hand-edit the generated copies under `skills/*/scripts/`, `skills/*/references/` or `skills/*/LICENSE`. The full launcher contract and receipt states are in [the workflow reference](references/workflow.md).

## Also by the author

- [permission-slips](https://github.com/kyisaiah47/permission-slips): Scoped, expiring grants for risky agent actions, issued only by a prompt you type.
- [commit-on-exit](https://github.com/kyisaiah47/commit-on-exit): Agents commit their own work before their session ends.
- [are-we-done-here](https://github.com/kyisaiah47/are-we-done-here): The exit check for coding agents.

## License

Copyright 2026 Isaiah Kim. The license in LICENSE permits installation, use, and private adaptation. [LICENSE](LICENSE) · [PRIVACY.md](PRIVACY.md)
