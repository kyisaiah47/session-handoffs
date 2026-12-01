[← Back to README](../README.md)

# 3. One ID, one session

*An operation ID can open at most one terminal and start at most one client, and the receipt never claims more than it saw.*

<img src="../assets/rule-3.png" width="100%" alt="Three panels. In panel 1, a grey clay hand presses a large round button and a fresh white robot walks out of a lit doorway holding a green relay baton. In panel 2, the hand presses the same button again, and a second doorway stays shut under a red X. In panel 3, the single robot works at a desk with the green baton while the second door stays closed.">

Agents retry. A tool call can time out and run again. A session can restart and repeat its last step. Two calls can race. A handoff that runs twice puts two agents on the same task in the same checkout, and neither agent knows about the other.

## The rule

Every launch names an operation ID. The launcher reserves the ID by creating the receipt file with an exclusive create before it touches a terminal. A second launch with the same ID finds the file, reports its current status, and returns without opening anything:

```python
try:
    fd = os.open(receipt, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
except FileExistsError:
    ...
    print(json.dumps({"id": args.id, "status": old.get("status"), "receipt": str(receipt), "launched": False,
                      "message": "ID already reserved; inspect the existing terminal and receipt before any new attempt"}))
    return 2
```

The receiver has a second lock. Before it starts the client, it creates `<id>.started` the same way. Reopening the runner file or running the receiver again cannot start a second client.

IDs contain 1 to 80 letters, digits, periods, underscores or hyphens. They start with a letter or digit, so an ID cannot point outside the state directory.

## Receipts say only what happened

The receipt moves through these states. None of these states means the task is done:

| Status | Evidence |
|---|---|
| `prepared` | Operation ID reserved; no terminal claim. |
| `terminal-requested` | The terminal launcher was requested; prompt acceptance is unverified. |
| `launch-uncertain` | Terminal launch failed or was ambiguous; inspect before taking another action. |
| `client-starting` | The terminal receiver claimed this operation and attempted the client. This is not model acceptance. |
| `client-start-failed` | The receiver could not start the executable. |
| `client-exited` | The client process exited; its code is recorded. This does not prove the task was completed. |

A failed or ambiguous launch stays reserved. The skill does not delete the receipt or pick a new ID to retry. Another attempt requires evidence that no earlier client is working and your decision to try again.

## Private by default

Receipts live under `$XDG_STATE_HOME/session-handoffs` or `~/.local/state/session-handoffs`. The launcher creates the directory with mode 0700 and refuses to use one that other users can read. Receipts are 0600. `handoff.py status` prints a receipt without the prompt. The launcher removes the prompt from the receipt once the client exits and leaves its SHA-256.

---

[← Previous](02-the-prompt-carries-the-task.md) (2. The prompt carries the task) · [Next →](04-only-you-start-one.md) (4. Only you start one)
