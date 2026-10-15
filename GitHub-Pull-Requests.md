# GitHub pull requests

For a comparison of service APIs and `peer` behavior, see [GitHub and GitLab differences](https://github.com/sgkim126/peer/wiki/GitHub-and-GitLab-Differences).

## Requirements and authentication

GitHub CLI (`gh`) must be installed and available on `PATH` for `peer init --github`, `peer review --github`, and `peer render --github`.
`peer` checks availability with `gh --version`; supplying a token does not remove this requirement.

For pull request input and publication, authenticate `gh` for `github.com` before running `peer`:

```bash
gh --version
gh auth login --hostname github.com
gh auth status --hostname github.com
```

`peer` delegates authentication to `gh`, which can use saved login credentials or a token supplied through `GH_TOKEN` or `GITHUB_TOKEN`.
For example, in CI you can set `GITHUB_TOKEN` instead of logging in interactively:

```bash
export GITHUB_TOKEN="..."
```

Authentication is required for remote input and publication, including for public repositories.
`peer init --github` only checks CLI availability and does not require authentication.

## Read a pull request

To read a GitHub pull request directly, set its repository in `.peer/config.toml`:

```bash
peer init --github --repo owner/repository
```

`--github` is optional for `peer init`; `--repo` alone also sets `github.repo`.
For an already initialized repository, set the repository in `.peer/config.toml`:

```toml
[github]
repo = "owner/repository"
```

Use credentials with read access to the repository's pull requests and pass the pull request number:

```bash
peer review --github 123
```

Use `--repo owner/repository` with `--github` to override `github.repo` for one review, or to supply the repository when it is not configured:

```bash
peer review --github 123 --repo owner/repository
```

`--github` selects the pull request's commits and loads its title, description, conversation comments, submitted review bodies, inline comment threads, and native commit comments, including bot comments.
Native commit comments are loaded for each PR commit from the target repository and, when identified and different, the source repository.
Conversation comments with a standalone `<!-- peer-review:conversation:v1 -->` marker are excluded from review input.
Older peer comments containing only duplicate-prevention fingerprints remain included, as do inline threads and submitted review bodies.
`--github` cannot be combined with a positional target, `--title`, `--body-file`, or `--comments-file`.
The pull request's commits and their history must be available in the local Git repository; the command does not fetch or check out the pull request.
The usual commit limit and merge-commit restrictions apply.
GitHub input requires both a repository from `--repo` or configuration and authenticated `gh` access.
Reviewing a local revision or commit range does not require `gh`, GitHub configuration, or GitHub authentication.
The default configuration leaves `github.repo` unset.
GitHub integration supports `github.com`.

Every run reloads the pull request's commits and context, and changes to that input affect the cache keys used to reuse review results.
The review stops if requests for PR metadata, commit lists, or comments fail, the commit list is incomplete, or the PR's base, head, source repository, or commit count changes while loading input.
Unavailable commit diffs leave native commit comments included without resolved line coordinates.
For private repositories, resolving these coordinates requires `Contents: read` permission for the [Get a commit endpoint](https://docs.github.com/en/rest/commits/commits#get-a-commit).
GitHub's [pull request commits endpoint](https://docs.github.com/en/rest/pulls/pulls#list-commits-on-a-pull-request) returns at most 250 commits.

Conversation comments and non-empty submitted review bodies become individual threads.
Inline comments retain their reply threads, including discussions on outdated code.
Threads retain the root comment's commit and file; right-side line locations use the matching current or original commit.
Left-side locations retain the file path without a line because the review context format does not identify diff sides.
Native commit comments become individual threads; their patch positions resolve to lines in the commented commit when possible.
Native comments on deleted lines retain the old file path without a commit or line.
Missing authors are recorded as `unknown`.

See [Reviewing changes](https://github.com/sgkim126/peer/wiki/Reviewing-Changes) for commit restrictions and how to answer knowledge questions before rerunning a review.

## Publish a review

Save the JSON produced by `peer review` as `review.json` before publishing it.
See [Output and exit status](https://github.com/sgkim126/peer/wiki/Output-and-Exit-Status) for rendering options.

Add `--github <PR_NUMBER>` to publish the review on that pull request.
When `--format` is omitted, `--github` defaults it to `github`:

```bash
peer render --repo owner/repository --github 123 < review.json
```

Publication uses `--repo` when supplied and otherwise `github.repo` from `.peer/config.toml`.
When `github.repo` is configured, the flag can be omitted:

```bash
peer render --github 123 < review.json
```

Publishing requires `gh` with credentials that have pull request write permission.
It does not require a local checkout, and an explicit `--repo` also removes the need for `.peer` configuration.
Explicit `--format terminal` or `--format markdown` cannot be combined with `--github`.
The command prints the number of posted comments and their URLs; warnings and errors go to stderr.
Without `--github`, GitHub rendering continues to print Markdown without `gh`, authentication, or network access.

### Comment placement

Findings and questions with a usable location are posted inline only when their location's commit uniquely resolves to the PR's current head.
Added lines and unchanged context lines within the current diff use the right side; deleted lines are not targeted.
A location without a line targets the changed file.
Unusable or failed line comments are retried as file comments when the commit and file still match.
Questions use their explicit location's commit, independently of `related_commits`.
Recommendations, items without a usable location, and feedback that cannot be posted as a line or file comment are each posted as separate conversation comments.
Review documents also publish a separate summary comment with stage details, with counts covering all findings even when some were posted inline.

### Duplicate prevention

Published comments contain hidden, versioned fingerprints.
Before posting, peer reads all pages of the PR's conversation and inline comments and skips previously published items.
Fingerprints include the feedback kind, content, file, and line, but exclude commit SHAs, so rebasing alone does not repeat the same feedback.
Summaries are tracked separately and ignore model, version, usage, cost, and iteration changes.
Comments without peer fingerprints are not treated as duplicates.

### Review input filtering

Summary conversation comments include a hidden `<!-- peer-review:conversation:v1 -->` marker so subsequent `peer review --github` runs exclude them from review input.
Individual feedback conversation comments, including publication fallbacks, do not receive this marker and remain included in review input, as do file and line comments.

### Publication failures

Publishing exits successfully when every new item has been posted as a line, file, or conversation comment.
If a response is lost or uncertain, peer reads the comments again before deciding whether a fallback is needed.
If the changed-file list cannot be loaded, peer posts the feedback as separate conversation comments.
Failed PR/comment lookups, a PR that changes while loading positions, and unsuccessful final publication return a non-zero status.
A later run skips items that were already published successfully.
Existing comments are never edited or deleted; duplicate prevention covers sequential reruns, without a lock between simultaneous publishers.
