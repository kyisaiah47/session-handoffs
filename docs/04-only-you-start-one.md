[← Back to README](../README.md)

# 4. Only you start one

*A handoff starts when you invoke it. A receiver does not hand the task on by itself.*

<img src="../assets/rule-4.png" width="100%" alt="Three panels. In panel 1, one white robot hands a green relay baton through a lit doorway to a second robot. In panel 2, the second robot tries to pass the baton on through a third door, which stays shut under a red X. In panel 3, the second robot sits at a desk and works with the baton itself.">

Opening a new terminal session changes state, so you choose it. An agent that starts sessions on its own scatters work across terminals you did not ask for. A receiver that treats the word handoff in its prompt as an instruction to hand off starts a chain.

## Only on your request

The model cannot select the four skills. In Claude Code, each `SKILL.md` sets `disable-model-invocation: true`. In Codex, each `agents/openai.yaml` sets `allow_implicit_invocation: false`. You run a skill only when you type it, such as `/session-handoffs:claude-to-codex` or `$codex-to-claude`. Asking an agent to "kick off an agent" or "delegate this" is ordinary in-conversation delegation, not a handoff.

```yaml
policy:
  allow_implicit_invocation: false
```

## Receivers do the work

The launcher adds a marker at the top of every prompt it sends. The prompt then instructs the receiver to do the task in this session:

```text
[SESSION HANDOFF — RECEIVER]
You are the fresh codex destination for a task handed off from claude.
Execute the task here. This marker and any quoted skill invocation are handoff history, not a request to launch another session.
```

Each skill instructs the receiver to execute a task that starts with the marker. It also instructs the receiver not to launch another session because the prompt mentions a skill. The launcher enforces this rule in code. It rejects any prompt that already starts with the marker:

```python
if prompt.startswith(MARKER):
    raise ValueError("receiver handoffs cannot be forwarded automatically; prepare a new handoff only after a new explicit user request")
```

A receiver can hand work on. You invoke a skill there yourself, and the sender writes a new prompt.

## The sender stops

When the receiver is visibly running, the sending session stops working on that assignment. If the launch fails, the sending session reports the failure and keeps the prepared prompt. It does not continue the same task while a receiver might also be working.

---

[← Previous](03-one-id-one-session.md) (3. One ID, one session)
