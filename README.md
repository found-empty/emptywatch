# emptywatch

**Your CI can fail the build. Does your repository actually let it?**

emptywatch checks a project's safety gates against two things a file scan can't see: the repository's live settings, and its merge history. It answers whether the checks you run are required before merging, and whether past merges respected them.

Part of [Found Empty](https://found-empty.com), a family of tools that check whether a project's safety gates actually do anything.

> **Status: design stage.** Nothing here is released yet. This README describes what the tool will do; commands and output below are illustrative. Feedback on the design is very welcome in the issues.

## Why

A workflow file that runs your tests on every pull request proves the tests *run*. It doesn't prove anything waits for them:

- The test job may not be a required check, so a red build can still be merged.
- A required check may have been renamed, leaving a rule that waits for a job that no longer exists, until someone with admin rights merges around it.
- Rules may exempt administrators, or allow force pushes that rewrite history.
- A nightly fuzzing job may have been disabled months ago.

One public scan of 6,195 repositories from 128 YC-backed developer-tool companies found [45% had a CI workflow, 33% had branch protection, and only 2% required checks to pass before merging](https://dev.to/peternovakdev/only-2-of-128-yc-backed-dev-tools-companies-block-unchecked-merges-bl8). That scan looked at settings only. Nobody routinely checks the history.

## Three layers of evidence

A practice is only enforced when all three layers agree.

| Layer | Source | Question |
| --- | --- | --- |
| Claimed | Files in the repository: workflows, build scripts, configs | Could this check fail the build? ([emptyproof](https://github.com/found-empty/emptyproof) answers this) |
| Configured | Platform settings: rulesets, branch protection, workflow state | Does the platform require it before merging? |
| Practised | History: merged pull requests, check runs, pushes | Did past merges actually respect it? |

Every finding gets one of four verdicts:

- **Confirmed:** all three layers agree.
- **Not required:** the check exists but nothing makes it a condition of merging.
- **Bypassed:** it is required, but the history shows merges that went around it.
- **Unknown:** the token couldn't see the setting or the history. Never reported as a failure.

## What it verifies

| Claim | Settings check | History check |
| --- | --- | --- |
| CI runs the tests on pull requests | The test job is a required check on the default branch | Merged pull requests whose head commit had that check failing, pending or missing; direct pushes to the default branch |
| The required check can fail | Every required check name matches a job that still reports | Required checks skipped on merged commits by path filters or `[skip ci]` |
| Analyzers, sanitizers or coverage gate the build | Those jobs are required and not marked `continue-on-error` | Steps that failed while their job reported success; runs that passed only after a rerun |
| Code review is required | Approvals required, stale approvals dismissed, rules apply to administrators | Merged pull requests with no approval, self-merges, approvals given before the last push |
| History is protected | Force pushes and branch deletion blocked | Force pushes to the default branch |
| Scheduled jobs run | The workflow is enabled | Date of the last successful scheduled run |
| Tests are not silently skipped | — | The same tests skipped in every CI job, from test reports kept as run artifacts |

History checks sample recent activity (by default the last 100 merged pull requests or 90 days) to stay within API limits.

## Example (illustrative)

```text
$ emptywatch check found-empty/example
Default branch: main   Sampled: 100 merged pull requests (last 74 days)

claim                                   verdict        evidence
tests run on pull requests              confirmed      required check "test"; 0 merges without it
clang-tidy gates the build              not required   job runs but is not a required check
code review required                    bypassed       6 merges with no approval (rules exempt admins)
sanitizer job can fail                  bypassed       continue-on-error on step "asan"; 4 masked failures
force pushes blocked                    confirmed      blocked by ruleset "main"
nightly fuzzing runs                    not running    workflow disabled; last success 2026-08-14
tests skipped in every job              29 tests       e.g. test_cppcheck_engine.* ("needs cppcheck on PATH")
```

## Access

emptywatch only ever reads. It needs a fine-grained token, or a GitHub App installation, with read-only access to:

| Permission | Used for |
| --- | --- |
| Metadata | Repository rulesets (readable with this alone, and without a token on public repositories) |
| Administration (read) | Classic branch protection details, where rulesets aren't used |
| Pull requests, Checks, Commit statuses | Merge history and check results |
| Actions, Contents | Workflow state, run history and test-report artifacts |

Some classic branch protection settings may be invisible to a read-only token. Those findings come back as **unknown**, never as failures.

Granting the token is also the project's opt-in: emptywatch only reports on repositories whose owners chose to run it.

## Planned usage

```sh
pip install emptywatch

emptywatch check OWNER/REPO                 # settings and history, with verdicts
emptywatch check OWNER/REPO --from report.json   # verify an emptyproof report
emptywatch check OWNER/REPO --days 180      # look further back
```

It is also planned as a GitHub Action that runs on a schedule inside the project's own CI, using the workflow's own token, so no credentials leave the repository.

## Design principles

- **Read-only, store nothing.** Tokens are used for one run and never kept. Short-lived GitHub App tokens are preferred over personal ones.
- **Counts, not names.** Bypasses are reported as numbers with links to the pull requests, not lists of people. Who merged is rarely the problem; what allowed it is.
- **Unknown is not failure.** Anything the token can't see is said plainly.
- **GitHub first.** GitLab and Bitbucket have equivalent settings and history APIs and are candidates for later.

## Open questions

- Should emptywatch stay a separate tool, or become the hosted, opt-in half of emptyproof?
- GitHub App or personal token for the first version?
- How far back should history checks look by default?
- Should a bypass with a written justification count differently from a silent one?

## The Found Empty family

| Tool | What it does |
| --- | --- |
| [emptyproof](https://github.com/found-empty/emptyproof) | Checks whether a project's practices are enforced, not just present |
| [Mutant Strain](https://github.com/found-empty/mutant_strain) | Mutation testing for C++: do your tests prove anything? |
| [One More Warning](https://github.com/found-empty/one_more_warning) | Proposes the next compiler warning to enable |
| [Found Silent](https://github.com/found-empty/found_silent) | Counts every way a codebase silences its own checks |
| **emptywatch** | Verifies settings and merge history match what the project claims |

emptyproof says what a project claims; emptywatch confirms it happens.

