# Contributing to Android skills

The upstream repository is [android/skills](https://github.com/android/skills).

## How to contribute today

**Public pull requests are not accepted** on `android/skills`. The repository also
uses GitHub's `collaborators_only` pull request policy, so forks cannot open PRs
against the upstream repo.

Use GitHub issues instead:

| Intent | Template |
| ------ | -------- |
| Bug in an existing skill | [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) |
| New skill or major gap | [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md) |

Feature requests should demonstrate a gap in both a fast model and a reasoning
model, per the issue template.

## Suggested issue format for fixes

When proposing documentation fixes (typos, broken links, Gradle verification
alignment), include:

1. **Affected skill path** (for example `wear/jetpack-compose-m3`)
2. **Problem** — what an agent or reader gets wrong today
3. **Proposed change** — diff or replacement text
4. **Why** — user impact or agent failure mode

You can prepare changes on a fork (see [SKILLS.md](SKILLS.md)) and paste the diff
into the issue for maintainers to apply.

## Skill authoring checklist

- YAML frontmatter: `name`, `description` (what + when), `license`, `metadata`
- Bump `metadata.last-updated` when content changes
- Prefer links to bundled `references/` over stale embedded CLI or API dumps
- Align Gradle verification with [GRADLE_VERIFICATION.md](GRADLE_VERIFICATION.md)
- Follow [Google's Open Source Community Guidelines](https://opensource.google/conduct/)
