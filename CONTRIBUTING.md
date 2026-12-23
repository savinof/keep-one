# Contributing

## Codex conversation history

Before each commit Codex creates, append one entry to [HISTORY.md](HISTORY.md).
Stage it with the work and inspect `git diff --cached -- HISTORY.md` before
committing. Give each new commit its own entry when one conversation produces
several commits. For an amend, update the entry for that commit.

Use the current UTC time (`date -u +%Y-%m-%dT%H:%M:%SZ`) and a concise,
descriptive title for the work in the entry heading. Record the current Codex
chat title on a separate line when it is available and suitable for the
repository. Omit that line when the title is unavailable or unsuitable.
Summarize the request, decision or change covered by the commit, and add
verification or remaining work when relevant. Use a short entry like this:

```markdown
