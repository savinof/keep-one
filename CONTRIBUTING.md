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
## 2026-01-15T10:30:00Z — Add order filters

**Codex chat title** — Improve order management

- Added status filters to the order list after confirming which states staff need.
- Verified the filtering behavior with synthetic order data.
```

Record only project-relevant details. Omit transcripts, unrelated conversation
content, private chat identifiers and links, credentials, and personal data.
Ordinary manual commits and GitHub-generated merge commits may omit entries.
