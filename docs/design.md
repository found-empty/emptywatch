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

## Beyond the README's table (proposed, **to review**)

The rule for what belongs here: emptyproof judges what the repository's files say; emptywatch judges what only the platform knows, through its API or its history. Each item below is invisible in the files. Each names the API it reads; a token that cannot read it gives **unknown**.

They need more read-only permissions than the README's access table lists: Administration for the Actions settings, Environments, Code scanning alerts, Secret scanning alerts, Dependabot alerts and Attestations. Each check names the permission it needs, so a narrower token loses only those checks.

### Merge gates

- **Who may report a required check.** A required check with no expected source (`integration_id` in a ruleset) is satisfied by a status of that name from anyone with write access or any app with `statuses: write`. Report each unpinned required check.
- **Rules that aren't enforced.** A ruleset in `evaluate` or `disabled` mode, and every bypass actor (roles, teams, apps), with whether its bypass is "always" or "pull requests only".
- **Stale bases.** Without "require branches to be up to date" (or a merge queue), a pull request is tested on an old base and can break the default branch when merged.
- **Merge queue gaps.** With a merge queue on, a required check from a workflow that has no `merge_group` trigger never reports, so the queue stalls or the check gets removed. This needs the queue setting from the API and the triggers from the files. Also report whether every queue entry, or only the group's head, must pass.
- **Code owners.** "Require review from code owners" with a CODEOWNERS file that has errors (`GET /repos/{owner}/{repo}/codeowners/errors`), or owners without write access: their approval cannot count.
- **Organization rules.** Rulesets and required workflows set at organization level, which the repository's files never show.

### Actions settings

- **Actions can approve pull requests.** With "Allow GitHub Actions to create and approve pull requests" on, a workflow can approve its own pull request and satisfy a required review.
- **Token default.** The default `GITHUB_TOKEN` permission: write unless a workflow narrows it. emptyproof sees `permissions:` blocks; only the API shows the default they narrow.
- **What code may run.** The allowed-actions policy (all, GitHub-only, or a selected list), and whether actions must be pinned to a full commit SHA (`sha_pinning_required`, since 2025-08).
- **Fork pull requests.** Which outside contributors' runs need approval (first-time, or all), and, for private repositories, whether fork pull requests get write tokens or secrets.
- **Self-hosted runners.** A self-hosted runner a public repository can use lets any fork pull request run code on that machine. Also report labels that workflows ask for with no runner online: those jobs queue until they time out, and their checks never report.

### Environments and secrets

- **Deployment gates.** For each environment the workflows deploy to: required reviewers, "prevent self-review", the wait timer, and which branches may deploy (an environment open to every branch protects nothing).
- **Where secrets live.** Secret names only, never values: a deploy credential stored at repository level instead of in its environment is readable by every workflow, `pull_request_target` ones included.

### Security features that need no file

- **Code scanning default setup.** CodeQL's default setup has no workflow file, so emptyproof cannot see it. Report whether it's on, its last analysis, and open alerts by severity and age.
- **Secret scanning** and its push protection, **Dependabot alerts** and **security updates** (which need no `dependabot.yml`), and **private vulnerability reporting** (beside `SECURITY.md`).
- These findings can also correct an emptyproof report given with `--from`: a CodeQL default setup counts as static analysis that runs.

### Releases

- **Immutable releases**, on or off (generally available since 2025-10).
- **Who published a release.** Whether its assets were uploaded by a workflow run or by a person, and whether they carry attestations (the attestations API, by digest).
- **Tags.** Whether tags are protected by a ruleset, since a moved tag silently changes what a release points to.
- **Release commits.** Whether a release's commit passed the required checks.

### History, beyond merges

- **Skipped is success.** A required check satisfied by a skipped job (`if:` or path filters): the merge looks gated but ran nothing.
- **A red default branch.** Push runs on the default branch that failed and stayed failed for days, and merges after which they first failed.
- **Scheduled jobs that fail.** Not only disabled ones: a schedule whose last N runs all failed is a gate nobody reads.
- **Flaky gates.** Reruns per merged pull request, and checks that passed only on a rerun.
- **Ignored updates.** Dependabot pull requests left open past a set age, and dependency alerts left open.

### Verdicts for settings (**to review**)

Most of these fit the four verdicts as a claim each ("only reviewed code merges", "a release is built by CI"). A few are openings rather than missing gates: secrets passed to fork pull requests, self-hosted runners on a public repository, Actions approving pull requests. Proposal: a fifth verdict, **exposed**, for a setting that lets untrusted code reach secrets, machines or approvals.

### First version

The merge gates, the Actions settings and the security features are single API reads and come first. Releases and the history checks need more calls per run and follow. Other services follow the order above.

## Beyond GitHub Actions (proposed, **to review**)

### Two kinds of service

- **Code hosts** hold the merge gates: GitHub, GitLab, Forgejo and Gitea (Codeberg), Bitbucket Cloud, Azure Repos.
- **CI services** run the jobs: GitHub Actions, GitLab CI, Forgejo Actions, Bitbucket Pipelines, Azure Pipelines, CircleCI, Buildkite, Jenkins, Travis CI, AppVeyor, Cirrus CI.

Most CI services report a status or check to the code host. So for every CI service, emptywatch can judge from the code host alone, with no CI token: is its check required, is the source pinned, did merges respect it, and does it still report at all. That is the first level, and it covers every service at once. The second level reads a CI service's own settings and history, with that service's read-only token, for what the code host can't show.

### Which services first

emptyproof's 489-project corpus (all hosted on GitHub, so biased towards it) has these CI files:

| Service | Projects |
| --- | --- |
| GitHub Actions | 444 |
| pre-commit configuration (pre-commit.ci or a workflow runs it) | 56 |
| Read the Docs | 31 |
| Travis CI | 21 |
| CircleCI | 15 |
| AppVeyor | 11 |
| GitLab CI | 10 |
| Azure Pipelines | 7 |
| Bazel CI (Buildkite) | 5 |
| Jenkins | 4 |
| Buildkite, sourcehut | 2 each |
| Cirrus CI, Cloud Build | 1 each |

Projects hosted on GitLab, Codeberg or Bitbucket are missing from that corpus by construction, and GitLab is the largest of them.

Proposed order:

1. **GitHub** as code host and Actions, plus the first level for every external CI that reports to GitHub.
2. **GitLab** as code host and CI, the largest outside GitHub.
3. **Forgejo and Gitea**, which are cheap to test (see Testing). Forgejo Actions mirrors GitHub's run API.
4. **Azure DevOps, CircleCI, Buildkite, Bitbucket and Jenkins**, by demand.
5. **Travis CI and AppVeyor**: mostly to confirm "not running" from their last build date. emptyproof already flags their configurations as defunct when they look dead.

### What each service's own API adds

| Service | Settings | History |
| --- | --- | --- |
| GitLab | "pipelines must succeed" (`only_allow_merge_if_pipeline_succeeds`), merges allowed on skipped pipelines, protected branches (`allow_force_push`, code owner approval), approval rules, protected and masked CI variables, runners | merge requests merged with a failed or missing pipeline; pipelines on the default branch |
| Forgejo, Gitea | branch protection: `enable_status_check` and `status_check_contexts`, required approvals | Actions runs (`/actions/runs`), shaped like GitHub's |
| Bitbucket Cloud | branch restrictions: `require_passing_builds_to_merge`, approvals, force pushes. Some merge checks the UI shows aren't in the API (unknown) | pull requests merged past failing builds; stopped builds don't block merges, a known gap |
| Azure DevOps | branch policies: build validation, minimum reviewers | each pull request's policy evaluations (approved, rejected, not applicable) |
| CircleCI | building fork pull requests with "pass secrets to forked pull requests" on (exposed), contexts restricted to groups | pipelines per branch; Insights reports flaky tests |
| Buildkite | fork pull requests built (`build_pull_request_forks`), skipped builds, branch filters | builds, flaky-test analytics |
| Jenkins | GitHub Branch Source's trust for fork pull requests (a fork's Jenkinsfile trusted, exposed) | builds per branch and pull request |
| Travis CI | `share_encrypted_env_with_forks` and `share_ssh_keys_with_forks` (exposed), `build_pull_requests` | last build date |
| AppVeyor, Cirrus CI | fork pull request and secret settings | last build date |

Exact field names come from each service's reference documentation when its reader is built. Some found here come from secondary sources and must be checked then.

### Testing

Each reader is tested at four levels:

1. **Recorded responses.** Real API responses, captured once and scrubbed of names and ids, are the unit tests' fixtures. This runs on every pull request, offline.
2. **Self-hosted services in containers.** Forgejo, with its Actions runner, is light enough to start on every pull request. A setup script gives repositories known settings through the API, makes merges that break them, and checks emptywatch's verdicts. Gitea shares most of the API. Jenkins (configured as code) and GitLab CE (about 4 GB of memory) run weekly.
3. **Canary repositories on hosted services.** The organization keeps one small public repository per hosted service: GitHub, gitlab.com, Codeberg, Bitbucket, an Azure DevOps public project, and CircleCI, Buildkite and AppVeyor connected to the GitHub canary. Each is set up with known good and bad settings. A weekly job checks them with read-only tokens kept as organization secrets, so an API change shows up as a failed job, not a wrong report.
4. **A sweep of real projects.** A weekly run over public projects, reading only what needs no token, as emptyproof's corpus sweep does: crashes and unknowns, not verdicts.

## Not decided yet

- Matching jobs to required checks across matrix names and reusable workflows.
- What the Action posts: a job summary only, or also a comment or check run.
