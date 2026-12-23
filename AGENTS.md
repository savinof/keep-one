# Instructions for coding agents

- Read [CONTRIBUTING.md](CONTRIBUTING.md), the repository roadmap if one exists, and the assigned GitHub issue. Check dependencies and open pull requests before starting.
- Work on one issue at a time in a dedicated branch. Keep PRs small, use Conventional Commits, and leave the PR open for review.
- Follow the repository's local checks. Report what changed, the commands and results, what remains untested, and decisions the maintainer should review.
- Before a merge, follow the [final PR review](CONTRIBUTING.md#final-pr-review). Update the issue and any roadmap entry after merge.
- Keep secrets and personal data out of code, logs, fixtures, and review material. Use synthetic test inputs and isolate automated tests from live services.

## KeepOne product boundaries

- Run photo analysis on demand for the month the user selects. Keep analysis on device and avoid full-library background scans.
- Keep deletion behind explicit user selection and confirmation.
- Use synthetic assets or a dedicated test library. Keep personal photos, videos, and library identifiers out of fixtures and review evidence.
