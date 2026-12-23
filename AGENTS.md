# Instructions for coding agents

- Read [CONTRIBUTING.md](CONTRIBUTING.md), the repository roadmap if one exists, and the assigned GitHub issue. Check dependencies and open pull requests before starting.
- Before coding, follow [Planning before implementation](CONTRIBUTING.md#planning-before-implementation). Use the `plan` skill when the maintainer asks to plan together and the skill is available.
- Work on one issue at a time in a dedicated branch. Keep PRs small, use Conventional Commits, and leave the PR open for review.
- Follow the repository's local checks. Report what changed, the commands and results, what remains untested, and decisions the maintainer should review.
- For every commit you create in Codex, stage a new entry in [HISTORY.md](HISTORY.md) with the changes it describes. Include a descriptive title and add the chat title separately when available. Follow the [entry format](CONTRIBUTING.md#codex-conversation-history).
- Before a merge, follow the [final PR review](CONTRIBUTING.md#final-pr-review), use `codex-app-tools:desktop-review` when available in Codex Desktop, and verify review and applicable CI evidence for the same PR head. Update the issue and any roadmap entry after merge.
- Keep secrets and personal data out of code, logs, fixtures, and review material. Use synthetic test inputs and isolate automated tests from live services.

## KeepOne product boundaries

- Analyze photos on device and on demand for the month the user selects. Avoid full-library background scans.
- Delete only the assets the user explicitly selects and confirms.
- Verify Photos behavior using synthetic assets or a dedicated test library. Keep personal photos, videos, and identifiers out of review evidence.
