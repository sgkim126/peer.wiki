# GitHub pull requests

## Read a pull request

To read a GitHub pull request directly, set its repository in `.peer/config.toml`:

```toml
[github]
repo = "owner/repository"
```

Then provide a token with read access to the repository's pull requests through `GITHUB_TOKEN` and pass the pull request number:

```bash
export GITHUB_TOKEN="..."
peer review --github 123
```

Use `--repo owner/repository` with `--github` to override `github.repo` for one review, or to supply the repository when it is not configured:

```bash
peer review --github 123 --repo owner/repository
```

`--github` selects the pull request's commits and loads its title, description, conversation comments, submitted review bodies, and inline comment threads, including bot comments.
Conversation comments with a standalone `<!-- peer-review:conversation:v1 -->` marker are excluded from review input.
Older peer comments containing only duplicate-prevention fingerprints remain included, as do inline threads and submitted review bodies.
`--github` cannot be combined with a positional target, `--title`, `--body-file`, or `--comments-file`.
The pull request's commits and their history must be available in the local Git repository; the command does not fetch or check out the pull request.
The usual commit limit and merge-commit restrictions apply.
GitHub input requires both a repository from `--repo` or configuration and a non-empty token, including for public repositories.
Reviewing a local revision or commit range does not require GitHub configuration or a token.
The default configuration leaves `github.repo` unset.
GitHub integration supports `github.com`.

Every run reloads the pull request's commits and context, and changes to that input affect the cache keys used to reuse review results.
A failed request or an incomplete commit list stops the review.
GitHub's [pull request commits endpoint](https://docs.github.com/en/rest/pulls/pulls#list-commits-on-a-pull-request) returns at most 250 commits.

Conversation comments and non-empty submitted review bodies become individual threads.
Inline comments retain their reply threads, including discussions on outdated code.
Threads retain the root comment's commit and file; right-side line locations use the matching current or original commit.
Left-side locations retain the file path without a line because the review context format does not identify diff sides.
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

Publishing requires a `GITHUB_TOKEN` with pull request write permission.
It does not require a local checkout, and an explicit `--repo` also removes the need for `.peer` configuration.
Explicit `--format terminal` or `--format markdown` cannot be combined with `--github`.
The command prints the number of posted comments and their URLs; warnings and errors go to stderr.
Without `--github`, GitHub rendering continues to print Markdown without authentication.

### Comment placement

Findings and questions with a usable location in the PR's current diff are posted inline on its current head.
Added lines use the right side of the diff and deleted lines use the left.
If a line number matches both an added line and a deleted line, the added line takes precedence.
A location without a line targets the changed file; unchanged lines are not used for inline comments.
Questions require exactly one related commit matching their location.
Recommendations, items without a usable location, and failed inline comments are collected into one conversation comment.
Review documents also include their summary and stage details, with counts covering all findings even when some were posted inline.

### Duplicate prevention

Published comments contain hidden, versioned fingerprints.
Before posting, peer reads all pages of the PR's conversation and inline comments and skips previously published items.
Fingerprints include the feedback kind, content, file, and line, but exclude commit SHAs, so rebasing alone does not repeat the same feedback.
Summaries are tracked separately and ignore model, version, usage, cost, and iteration changes.
Comments without peer fingerprints are not treated as duplicates.

### Review input filtering

New conversation comments also include a hidden `<!-- peer-review:conversation:v1 -->` marker so subsequent `peer review --github` runs exclude them from review input.
This includes comments containing summaries, collected feedback, or inline publication fallbacks.
File and line comments do not receive this marker.

### Publication failures

Publishing exits successfully when every new item has been posted inline or collected in the conversation comment.
If a response is lost or uncertain, peer reads the comments again before deciding whether a fallback is needed.
If the changed-file list cannot be loaded, peer collects the feedback in a conversation comment.
Failed PR/comment lookups, a PR that changes while loading positions, and unsuccessful final publication return a non-zero status.
A later run skips items that were already published successfully.
Existing comments are never edited or deleted; duplicate prevention covers sequential reruns, without a lock between simultaneous publishers.
