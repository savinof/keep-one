# Contributing

## From issue to merge

1. Agree on a testable outcome in a GitHub issue. Check the roadmap if the repository has one, dependencies, and open PRs.
2. Start a dedicated branch from the latest default branch. For example, use `feat/42-export` or `codex/docs-42-contribution-guide`.
3. Keep the PR focused on one reviewable outcome. Split independent changes and explain their order. Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commits and PR titles.
4. Open a PR using the [PR template](.github/pull_request_template.md). Use `Closes #<number>` when the PR completes the issue and `Refs #<number>` for partial work. Leave the PR open for review.
5. Complete the [final PR review](#final-pr-review) before merging.
6. After merge, reconcile the linked issue and any roadmap entry. Record remaining work in follow-up issues.

## Final PR review

Review the latest published PR diff against its base. Check acceptance criteria,
test evidence, and unresolved feedback. Reproduce automated findings where
possible. Fix valid findings and explain disagreements with evidence. Recheck
affected paths after revisions. Confirm the commit to be merged matches the
reviewed PR head SHA. Review any newer head before merging it.

When reviewing in Codex Desktop, apply the `codex-app-tools:desktop-review`
skill if available. Use it for actionable inline comments and verified diff
links. If the skill is unavailable, record that limitation and complete the
technical review using file and line references.

## Verification

- Run the repository's documented checks for the affected behavior. Add or update tests when the change needs regression coverage.
- Record exact commands and results in the PR. Identify manual checks, skipped or unavailable checks, and pre-existing failures. Treat an empty test run as missing evidence.
- For documentation changes, verify links, paths, examples, and checklist formatting. Run `git diff --check <base>...HEAD` after committing, replacing `<base>` with the PR base ref.
- Use synthetic fixtures. For changes to stored data, permissions, or deployment, describe risks and recovery steps in the PR and follow the repository's authorization policy.

## Documentation and decisions

Update affected setup, usage, and behavior documentation. For significant
architecture decisions, use the [decision record template](docs/decisions/template.md).
Record proposed decisions with the appropriate status.

## KeepOne local checks

Use full Xcode with an installed iOS Simulator runtime and XcodeGen 2.38.0 or
newer. Run these commands from the repository root:

```sh
xcodebuild -version
xcodegen --version
xcodegen generate
xcrun simctl list devices available
xcodebuild test -scheme KeepOne -destination 'platform=iOS Simulator,name=iPhone 17'
```

Choose an installed simulator name from the list if iPhone 17 is unavailable.
Use [project.yml](project.yml) for project configuration changes, then
regenerate the Xcode project. Review generated project changes before including
them in a PR.

For changes to the Photos flow, use synthetic assets in a dedicated simulator
or test library. Check the affected permission, selection, and confirmation
states. For deletion changes, verify that cancelling leaves all assets in place
and confirming affects only the selected test assets. Report any interactive
scenario that remains unverified.
