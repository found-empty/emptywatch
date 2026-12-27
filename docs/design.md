# emptywatch design

Status: initial design, for review. Nothing here is built yet. Each decision gives its reason; the ones marked **to review** are proposals the README left open.

## Decided

- **A separate tool.** emptywatch is its own package and CLI, not a mode of emptyproof. emptyproof stays offline by default; network and token code live here. emptywatch reads an emptyproof JSON report with `--from` to learn what the project claims (the Claimed layer).
- **Token first.** The CLI takes a fine-grained, read-only token (`GITHUB_TOKEN` in the environment). The GitHub Action uses the workflow's own `GITHUB_TOKEN`, so no credential leaves the repository. A GitHub App comes later, for a hosted service.
- **GitHub first.** GitLab and Bitbucket later, behind the same verdict model.

## Proposed

### Stack

Python 3.10+, packaged for `pip install emptywatch`, with the same gates as emptyproof: ruff, mypy strict, pytest with branch coverage, mutation testing, and emptyproof itself on CI. Dependencies kept small: an HTTP client and nothing else; GitHub's REST and GraphQL APIs are called directly, not through an SDK.

### Shape

Three stages, like emptyproof's extractors, facts and questions:

1. **Collect.** Readers fetch one kind of evidence each: rulesets, classic branch protection, workflow state, merged pull requests with their head commits' check runs, pushes to the default branch. Each returns facts or an `Unknown` naming what the token could not see.
2. **Match.** Each claim (from `--from`, or from emptywatch's own reading of the workflows when there is no report) is matched to the facts: which required check is this job, which runs are this check.
3. **Judge.** Each claim gets one verdict: confirmed, not required, bypassed, unknown (and not running, for scheduled jobs). Verdict rules live in data files, not code, as emptyproof's policy tables do.

### Unknown (**to review**)

The README says unknown is never reported as a failure. Proposal: the verdict stays **unknown**, shown as such, never as "bypassed" or "not required". But `emptywatch check` exits non-zero when any verdict is unknown, unless `--allow-unknown` is given, so that a CI run whose token cannot see the settings does not pass quietly. This is emptyproof's rule for unknown answers.

### History window (**to review**)

Default: the last 100 merged pull requests or 90 days, whichever is fewer, as the README says. `--days` and `--prs` widen it. The report always says what it sampled. A setting changed inside the window splits it: merges before the change are judged by the old rules and reported apart, so a fix made last week does not hide, or get blamed for, older bypasses.

### Explained bypasses (**to review**)

A bypass stays a bypass. One with a written reason (a linked issue, or a comment on the pull request naming why) is counted apart as "bypassed, explained", in the same way emptyproof counts a justified suppression apart from a bare one. It never turns into confirmed.

### Counts, not names

Findings give counts and links to pull requests, never a list of people, as the README says. The JSON output has no user fields at all.

### Store nothing

No cache on disk and no telemetry. Each run fetches what it needs and forgets it. API rate limits are met by the sampling window, by GraphQL batching, and by stopping with unknown verdicts (not a failure) when the limit runs out.

## Not decided yet

- Matching jobs to required checks across matrix names and reusable workflows.
- What the Action posts: a job summary only, or also a comment or check run.
