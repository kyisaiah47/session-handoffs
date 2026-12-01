[← Back to README](../README.md)

# 2. The prompt carries the task

*The receiver inherits only the prompt from the sender. The prompt contains everything the receiver needs and no secrets.*

The receiver starts with no memory of the sending session. It does not see the conversation, the files the sender read or the decisions the two of you made. The prompt the sender writes is its only link to the task.

The sender writes for a reader who knows nothing. A prompt that says "carry on with the fix" fails. A prompt that names the repo, the branch, the failing test and what passing looks like works.

## The rule

The sending skill writes a UTF-8 prompt file.

- The prompt contains the objective, acceptance criteria and the next concrete action.
- The prompt contains absolute project and reference paths, the branch or worktree, and any running server.
- The prompt contains completed work and the evidence for it, with commit IDs where useful.
- The prompt contains decisions already settled, constraints, and unrelated work to leave alone.
- The prompt contains the exact verification commands and what a passing result looks like.
- The prompt states the authorization that exists and where it stops. A handoff does not authorize deployment, purchases, external messages or unrelated edits.

An example:

```text
Finish the pagination change in /home/you/code/api on branch feat/pagination.
Done: cursor encoding in src/page.ts (commit 3f2a91c); unit tests pass.
Next: wire the cursor into GET /orders and add the integration test.
Verify: npm test -- orders  (all green, including the new test).
Leave alone: the unrelated edit in config/settings.json.
Not authorized: deploys or pushes to main.
```

## What does not go in

Passwords, tokens, private account details and unrelated history stay out. The receiver can use only the tools, accounts, project instructions and permissions configured in its own environment. The prompt never promises inherited sign-ins or trust.

## Limits the launcher enforces

The launcher strips the prompt and refuses it when it is empty, contains a NUL character or is larger than 60 KB. Large material belongs in project files that the prompt names by absolute path:

```python
if len(prompt.encode("utf-8")) > 60_000:
    raise ValueError("prompt exceeds 60 KB; put large supporting material in project files and reference their absolute paths")
```

`--cwd` is required, because session history and project instructions can depend on the starting directory. The launcher resolves it and refuses a path that is not an existing directory.

The prompt reaches the destination as one command-line argument, so the process list and the destination's normal history can show it. Keep secrets out of the prompt for that reason.

---

[← Previous](01-fresh-and-interactive.md) (1. Fresh and interactive) · [Next →](03-one-id-one-session.md) (3. One ID, one session)
