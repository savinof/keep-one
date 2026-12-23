# Contributing

## From issue to merge

1. Agree on a testable outcome in a GitHub issue. Check the roadmap if the repository has one, dependencies, and open PRs. Complete [planning](#planning-before-implementation) before coding.
2. Start a dedicated branch from the latest default branch. For example, use `feat/42-export` or `codex/docs-42-contribution-guide`.
3. Keep the PR focused on one reviewable outcome. Split independent changes and explain their order. Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commits and PR titles.
4. Open a PR using the [PR template](.github/pull_request_template.md). Use `Closes #<number>` when the PR completes the issue and `Refs #<number>` for partial work. Leave the PR open for review.
5. Complete the [final PR review](#final-pr-review) before merging.
6. After merge, reconcile the linked issue and any roadmap entry. Record remaining work in follow-up issues.

## Planning before implementation

Record the implementation plan in the issue or link it from a draft PR before
coding. For a small change, note the approach and the checks that will show it
works. For larger changes, identify affected components, dependencies,
acceptance checks, decisions still open, and recovery steps where relevant.

When the maintainer explicitly asks to plan together, use the Codex `plan`
skill if available. Capture the agreed approach and open decisions in the
issue or linked plan. Wait for authorization to implement when the request
covers planning only. If the skill is unavailable, use this section and record
the agreed plan in the same place.

For changes to stored data, payments, permissions, external integrations, or
concurrency, have someone independent of the implementation review the plan
before coding. Resolve blocking findings and have independent QA derive
targeted checks from the acceptance criteria. Include applicable failure,
retry, and recovery cases. Use synthetic data for those checks.

## Final PR review

Review the latest published PR diff against its base. Check acceptance criteria,
test evidence, and unresolved feedback. Reproduce automated findings where
possible. Fix valid findings and explain disagreements with evidence. Recheck
affected paths after revisions. Use an independent reviewer for changes that
required independent plan review.

Record the reviewed head SHA, review outcome, and applicable CI results in
the PR. Verify that required checks passed on that same head. Review any
newer head and recheck its CI before merging. Pin the merge to the reviewed
head SHA when the merge tool supports it.

When reviewing in Codex Desktop, apply the `codex-app-tools:desktop-review`
skill if available. Use it for actionable inline comments and verified diff
links. If the skill is unavailable, record that limitation and complete the
technical review using file and line references.

## Verification

- Run the repository's documented checks for the affected behavior. Add or update tests when the change needs regression coverage.
- Record exact commands and results in the PR. Identify manual checks, skipped or unavailable checks, and pre-existing failures. Treat an empty test run as missing evidence.
- For documentation changes, verify links, paths, examples, and checklist formatting. Run `git diff --check <base>...HEAD` after committing, replacing `<base>` with the PR base ref.
- Use synthetic fixtures. For changes to stored data, permissions, or deployment, describe risks and recovery steps in the PR and follow the repository's authorization policy.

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

## Documentation and decisions

Update affected setup, usage, and behavior documentation. For significant
architecture decisions, use the [decision record template](docs/decisions/template.md).
Record proposed decisions with the appropriate status.

## KeepOne local checks

Use full Xcode, an installed iOS Simulator runtime, and XcodeGen 2.38.0 or
newer. Run these commands from the repository root for relevant app changes:

```sh
xcodegen generate
xcrun simctl list devices available
xcodebuild test -scheme KeepOne -destination 'platform=iOS Simulator,name=iPhone 17'
```

Choose an installed simulator name if iPhone 17 is unavailable. Edit
[project.yml](project.yml) for project configuration changes and regenerate.
For Photos changes, check the affected permission, selection and confirmation
states with synthetic assets. Verify cancellation preserves all assets and
confirmation affects only selected test assets for deletion changes.
