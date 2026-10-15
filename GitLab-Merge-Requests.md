# GitLab merge requests

For a comparison of service APIs and `peer` behavior, see [GitHub and GitLab differences](https://github.com/sgkim126/peer/wiki/GitHub-and-GitLab-Differences).

## Requirements and authentication

GitLab CLI (`glab`) must be installed and available on `PATH` for `peer init --gitlab`, `peer review --gitlab`, and `peer render --gitlab`.
`peer` checks availability with `glab --version`; supplying a token does not remove this requirement.

For merge request input and publication, authenticate `glab` for `gitlab.com` before running `peer`:

```bash
glab --version
glab auth login --hostname gitlab.com
glab auth status --hostname gitlab.com
```

`peer` delegates authentication to `glab`, which can use saved login credentials or a token supplied through `GITLAB_TOKEN`.
For example, in CI you can set `GITLAB_TOKEN` instead of logging in interactively:

```bash
export GITLAB_TOKEN="..."
```

Authentication is required for remote input and publication, including for public projects.
`peer init --gitlab` only checks CLI availability and does not require authentication.

## Read a merge request

To read a GitLab merge request directly, set its target project in `.peer/config.toml`:

```bash
peer init --gitlab --repo group/subgroup/project
```

For an already initialized repository, set the target project in `.peer/config.toml`:

```toml
[gitlab]
repo = "group/subgroup/project"
```

Use credentials with read access to the project's API and pass the merge request's project-local number (IID):
For standard access token scopes, use `read_api` or `api`; see [GitLab's access token scopes](https://docs.gitlab.com/security/tokens/access_token_scopes/).

```bash
peer review --gitlab 123
```

Use `--repo group/subgroup/project` with `--gitlab` to override `gitlab.repo` for one review, or to supply the project when it is not configured:

```bash
peer review --gitlab 123 --repo group/subgroup/project
```

Repository paths support nested subgroups and must identify the target project, including for merge requests from forks.
Use a namespace/project path, not a URL or numeric project ID.
Include `--gitlab` when initializing for GitLab; `peer init --repo` without a selector sets `github.repo`.

`--gitlab` selects the merge request's commits and loads its title, description, and discussion threads, including replies and bot comments.
Native commit discussions are loaded for each MR commit from the target project and, when identified and different, the source project.
System, internal, and confidential notes are excluded from review input.
Notes with a standalone `<!-- peer-review:conversation:v1 -->` marker are also excluded, while unmarked replies in the same thread remain included.
Comments containing only duplicate-prevention fingerprints remain included, as do resolved discussions.

`--gitlab` cannot be combined with `--github`, a positional target, `--title`, `--body-file`, or `--comments-file`.
The merge request's commits, diff base, and their history must be available in the local Git repository; the command does not fetch or check out the merge request.
The local Git history determines commit order, and the API commit list must match the complete range from the MR's diff base to its head.
The usual commit limit and merge-commit restrictions apply.
GitLab input requires both a project from `--repo` or configuration and authenticated `glab` access.
Reviewing a local revision or commit range does not require `glab`, GitLab configuration, or GitLab authentication.
The default configuration leaves `gitlab.repo` unset.
GitLab integration supports GitLab.com only.

Every run reloads the merge request's commits and context, and changes to that input affect the cache keys used to reuse review results.
Failed requests, including requests for source-project commit discussions, stop the review.
The review also stops if the diff references are not ready, the commit list is incomplete or inconsistent, or the MR's project identity, source project, branches, or diff references change while loading input.

Discussion replies retain their threads, including discussions on outdated code.
New-side text locations retain the matching diff head, file path, and line.
Old-side locations retain the old file path without a commit or line.
File, image, and incomplete positions retain a file path without a line when available.
Native commit discussions retain the requested commit when their notes do not identify one, subject to the same location rules.
Missing authors are recorded as `unknown`.

To answer knowledge questions or resolve blocking clarification, add the missing information to the merge request description or a human-authored discussion comment, then rerun the review with `--gitlab`.
See [Reviewing changes](https://github.com/sgkim126/peer/wiki/Reviewing-Changes) for commit restrictions and review completion rules.

## Publish a review

Save the JSON produced by `peer review` as `review.json` before publishing it:

```bash
peer review --gitlab 123 > review.json
```

See [Output and exit status](https://github.com/sgkim126/peer/wiki/Output-and-Exit-Status) for rendering options.
Add `--gitlab <MR_IID>` to publish the review on that merge request.
When `--format` is omitted, `--gitlab` defaults it to `gitlab`:

```bash
peer render --repo group/subgroup/project --gitlab 123 < review.json
```

Publication uses `--repo` when supplied and otherwise `gitlab.repo` from `.peer/config.toml`.
When `gitlab.repo` is configured, the flag can be omitted:

```bash
peer render --gitlab 123 < review.json
```

Publishing requires `glab` with credentials that have API write access and permission to create discussions and notes in the target project.
For standard access token scopes, use `api`; `read_api` does not grant write access.
See [GitLab's access token scopes](https://docs.gitlab.com/security/tokens/access_token_scopes/).
It does not require a local checkout, and an explicit `--repo` also removes the need for `.peer` configuration.
Only `--format gitlab` can be combined with `--gitlab`, and `--github` cannot be supplied alongside it.
The command prints the number of posted comments and their URLs; warnings and errors go to stderr.
Without `--gitlab`, GitLab rendering prints Markdown with GitLab links without `glab`, authentication, or network access:

```bash
peer render --format gitlab --repo group/subgroup/project < review.json
```

Review JSON produced with `--gitlab` records the target and source project IDs, MR IID, and diff references.
Publishing checks that this snapshot still matches the MR and that referenced commits belong to it, allowing stage range starts to match the MR's base or start SHA.
JSON without this source metadata must still identify the current MR head; when `ordered_commits` is present and non-empty, its last commit must match that head.
If the snapshot has changed, review the current MR before publishing again.

### Comment placement

Findings and questions with a usable location are posted as MR discussions using the diff of the commit they refer to, including earlier commits still in the MR.
Added lines use their new-side line number; unchanged context lines include both old and new line numbers.
Deleted lines are not targeted by line comments.
A location without a line targets the changed file.
When a line position is unavailable or explicitly rejected, peer tries a file discussion, then a native discussion on the target commit, then a separate MR discussion without a position.
These fallbacks apply to unavailable targets and specific position or commit validation errors; other publication errors stop the command.

Questions use their explicit location's commit, independently of `related_commits`.
Questions without a location and structural recommendations use a native commit discussion when their related commits identify one distinct commit; otherwise they use an MR discussion.
Every feedback item is posted separately.
Review documents also publish a separate MR summary note with stage details, with counts covering all findings even when some were posted on files or commits.

### Duplicate prevention

Published comments contain hidden, versioned fingerprints.
Before posting feedback, peer reads all pages of the MR's discussions and native discussions on every current MR commit in the target project, then skips previously published items.
Fingerprints include the feedback kind, content, file, and line, but exclude commit SHAs.
Native discussions on commits no longer in the MR are outside this duplicate check.
Summaries are tracked separately and ignore model, version, usage, cost, and iteration changes.
Resolved notes and older combined feedback comments still count as duplicates; system, internal, and confidential notes do not.
Comments without peer fingerprints are not treated as duplicates.

### Review input filtering

Summary notes include a hidden `<!-- peer-review:conversation:v1 -->` marker so subsequent `peer review --gitlab` runs exclude those notes from review input.
Individual feedback discussions, including line, file, commit, and MR fallbacks, do not receive this marker and remain included in review input.
Unmarked replies to a summary note remain included.

### Publication failures

Publishing exits successfully when every new item and any new summary have been posted or confirmed as already published.
The MR snapshot and branch names are checked again before each post; changes stop publication with a non-zero status.
Unavailable commit diffs reported as HTTP 404 or 413 skip line and file positions and allow commit discussion fallback; other diff lookup failures stop publication.
Authentication failures, permission errors, rate limits, and errors that do not specifically reject a position or commit stop publication rather than trigger a fallback.

If a response is lost or uncertain, peer reads the relevant MR or commit discussions again to confirm the comment by its fingerprint.
If confirmation fails or the comment cannot be found, publication stops without posting a fallback that might duplicate it.
Feedback and summary notes are each limited to 1,000,000 characters, checked before posting; the total across separate notes may exceed that limit.
Failures report the counts and URLs of any comments already posted, and a later run skips items it finds already published successfully.
Existing comments are never edited or deleted; duplicate prevention covers sequential reruns, without a lock between simultaneous publishers.
