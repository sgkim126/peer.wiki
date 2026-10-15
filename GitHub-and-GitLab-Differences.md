# GitHub and GitLab differences

`peer` uses the same review stages and feedback types for GitHub pull requests and GitLab merge requests.
The services expose different comment and diff structures, which require different input mappings and publication requests.

For commands and setup, see [GitHub pull requests](https://github.com/sgkim126/peer/wiki/GitHub-Pull-Requests) and [GitLab merge requests](https://github.com/sgkim126/peer/wiki/GitLab-Merge-Requests).

## Repository identity and authentication

| Setting | GitHub | GitLab |
| --- | --- | --- |
| Repository path accepted by `peer` | `owner/repository` | `group/project` or `group/subgroup/project` |
| Initialization command | `peer init --github --repo owner/repository` | `peer init --gitlab --repo group/subgroup/project` |
| Review selector | `--github <PR_NUMBER>` | `--gitlab <MR_IID>` |
| Default repository | `github.repo` | `gitlab.repo` |
| Required CLI on `PATH` | GitHub CLI (`gh`) when using `--github` | GitLab CLI (`glab`) when using `--gitlab` |
| Authentication | Managed by `gh`, using saved login credentials or token environment variables | Managed by `glab`, using saved login credentials or token environment variables |
| Token environment variable examples | `GH_TOKEN`, `GITHUB_TOKEN` | `GITLAB_TOKEN` |

The repository identifies the target of the PR or MR, including when the source branch is in a fork.
GitLab's nested namespaces account for its longer project paths; `--repo` accepts a path rather than a numeric project ID or full URL.
GitLab review JSON also retains numeric project IDs from the API so publication can check the reviewed project identity.

Both integrations require the corresponding CLI and authenticated access for remote input and publication, including for public repositories.
Supplying a token does not remove the CLI requirement.
Rendering saved JSON without a publication flag needs neither CLI, service authentication, nor network access.
The CLI currently only supports `github.com` and `gitlab.com`; self-hosted instances are not supported yet.
`peer init --repo` defaults to GitHub; `--github` makes that choice explicit, while `--gitlab` sets `gitlab.repo` instead.
The initialization selectors each require `--repo` and cannot be used together.
An explicit `peer init --github` or `peer init --gitlab` checks the corresponding CLI's availability without requiring authentication; `peer init --repo` alone does not require either CLI.
For an already initialized repository, edit `.peer/config.toml` or pass `--repo` to the review or renderer.

## How discussions become review context

GitHub exposes PR conversation comments, submitted reviews, review comments on diffs, and native commit comments as separate resources.
Its review-comment responses carry reply IDs, while native commit-comment responses do not provide the same reply structure.

GitLab's discussion endpoints return threads containing notes for both merge requests and repository commits.
These API shapes determine how `peer` reconstructs the discussion supplied to the model.

See [GitHub review comments](https://docs.github.com/en/rest/pulls/comments), [GitHub commit comments](https://docs.github.com/en/rest/commits/comments), and [GitLab discussions](https://docs.gitlab.com/api/discussions/).

| Input | GitHub mapping in `peer` | GitLab mapping in `peer` |
| --- | --- | --- |
| General discussion | Each conversation comment and non-empty submitted review body becomes a thread. | Notes remain grouped by discussion ID. |
| Replies on code | Review comments are grouped using their root reply ID. | Notes and replies remain in their discussion. |
| Native commit feedback | Each commit comment becomes an independent thread. | Commit discussion replies remain together; repeated note IDs are deduplicated. |
| Excluded input | Unsubmitted or empty review bodies and marked PR conversation comments. | System, internal, confidential, and marked notes. |

Both integrations include bot comments and load native commit feedback for every reviewed commit from the target repository and, when identified and different, the source repository.
That shared behavior lets later reviews use discussion that happened directly on commits.
Failure to read those comments, including in the source repository, stops input loading.

### Summary filtering

Both publishers mark only their summary with `<!-- peer-review:conversation:v1 -->` and leave individual feedback available to later reviews.
On GitHub, the input filter checks PR conversation comments; it does not remove review bodies, inline comments, or native commit comments based on that marker.
On GitLab, the filter checks individual notes across both MR and commit discussions.
It removes a marked note while retaining unmarked replies in the same thread.
The different filtering scope is a `peer` policy applied to the services' different discussion structures.

## Selecting commits and preserving the reviewed snapshot

GitHub's PR response supplies a commit count, and its [PR commits endpoint](https://docs.github.com/en/rest/pulls/pulls#list-commits-on-a-pull-request) returns at most 250 commits.
`peer` uses the returned order, requires the count to match, rejects duplicate commits, and requires the last commit to be the PR head.
For a multi-commit review, the cumulative diff starts at the first listed commit's parent.
This keeps the review based on the PR's listed commits even if its target branch has moved.

GitLab exposes `diff_refs` for the current MR diff: `base_sha` identifies the merge base, `start_sha` the target-side commit, and `head_sha` the source head.
These fields can be temporarily empty while GitLab prepares the diff.
See the [merge request response fields](https://docs.gitlab.com/api/merge_requests/#get-single-mr).
`peer` requires usable diff references, derives commit order from local Git, and checks that the API commit set exactly matches `base_sha..head_sha`.
It uses `base_sha` for the cumulative review diff.

These are peer's current target-resolution strategies and may change in future versions.
Neither service requires these exact algorithms.
Both require the selected commits and necessary history locally, perform no fetch or checkout, enforce the configured commit limit, and reject merge commits.

The GitLab integration saves the target project, source project, MR IID, and diff references in the review JSON's `source` field.
Its publisher rejects a changed snapshot, checks referenced commits against the current MR, and rechecks the snapshot and branch names before every post.
JSON without source metadata must still identify the current MR head.

The GitHub integration does not save an equivalent PR snapshot in review JSON.
Its publisher loads the current PR and commit list, then checks the PR base and head again after successfully loading changed files.
It does not perform GitLab's complete saved-snapshot comparison or recheck before every post.
Consequently, an old GitLab review can be rejected before publication, while GitHub may publish old feedback as conversation comments when its locations no longer qualify for inline placement.

## Where feedback is published

GitHub review comments identify a commit, path, line, and diff side.
GitLab diff discussions carry base/start/head SHAs, old/new paths, and old/new line coordinates; unchanged lines use both line coordinates.
`peer` therefore builds different position payloads for the same kind of finding.
See the [GitHub position parameters](https://docs.github.com/en/rest/pulls/comments#create-a-review-comment-for-a-pull-request) and [GitLab diff discussion parameters](https://docs.gitlab.com/api/discussions/#create-a-new-thread-in-the-merge-request-diff).

Although GitHub supports review comments on earlier commits, peer currently restricts line and file comments to the PR's current head.
Feedback targeting earlier commits is published as PR conversation comments.
This avoids attaching a line from an earlier commit to the same line number in a different tree.

The GitLab publisher instead builds positions from each feedback item's commit and its first parent, so it can keep feedback attached to earlier commits that are still in the MR.
GitLab's use of commit discussions is likewise an integration choice to preserve a commit target when line or file placement is unavailable.
MR discussions with a commit position and native repository commit discussions are separate destinations.

Both APIs support deleted-side comments, but `peer` publishes line feedback only against added or unchanged context lines.
Its feedback locations identify a commit and file line without a diff side; a file discussion can still be used when a line cannot be represented.

| Publication choice | GitHub | GitLab |
| --- | --- | --- |
| Available destinations, in fallback order | PR line comment -> PR file comment -> PR conversation comment | MR line discussion -> MR file discussion -> native commit discussion -> MR discussion without a position |
| Located question | Uses its explicit location's commit; only the current head qualifies for line/file placement. | Uses its explicit location's commit, including earlier current MR commits. |
| Unlocated question or recommendation | PR conversation comment. | Native commit discussion if related commits identify one distinct commit; otherwise an MR discussion. |
| Summary | Separate PR conversation comment. | Separate MR note. |

Unavailable destinations are skipped, and retries depend on the failure rules below.
Every feedback item is posted separately on both services.

For example, suppose a review contains commits `A` and `B`, with `B` as the current head, and reports a finding on line 20 of `src/cache.rs` in `A`.
GitHub publication puts that finding in a PR conversation comment, preserving its reference to `A` rather than moving the comment to line 20 in `B`.
GitLab publication can place it on `A`'s line or file diff within the MR; if those positions are unavailable, it can use a native discussion on `A`.
The finding itself is unchanged; the integrations choose different destinations for it.

## Failure and recovery policies

Both services can accept a comment even when the client loses its response.
Both integrations use fingerprints to look for the comment again, but the current publishers differ in when they permit another destination or stop.
These are implementation policies in the [GitHub publisher](https://github.com/sgkim126/peer/blob/main/src/github/publish.rs) and [GitLab publisher](https://github.com/sgkim126/peer/blob/main/src/gitlab/publish.rs).

| Situation | GitHub behavior in `peer` | GitLab behavior in `peer` |
| --- | --- | --- |
| Diff lookup fails during publication | Any failure to load the PR changed-file list sends feedback to conversation comments. | Commit-diff HTTP 404 or 413 skips positions and allows commit fallback; other errors stop publication. |
| A line/file post is rejected | Definite failures allow the next available destination. | Only specific position or commit validation errors allow fallback; authentication, permission, rate-limit, and other errors stop publication. |
| An inline response is uncertain and a successful lookup does not find its fingerprint | The item can proceed to a file or conversation fallback. | Publication stops without trying another destination. |
| Confirmation lookup itself fails | Publication stops. | Publication stops. |
| Publication fails after some successful posts | The command reports the error without returning the accumulated publication report. | The error includes counts and URLs for comments already posted. |

GitLab's confirmation rule keeps an unconfirmed post from being followed by another post of the same item elsewhere.
GitHub's inline recovery allows progress through fallbacks after reconciliation finds no matching comment.
Uncertain final conversation posts on GitHub still require confirmation to succeed.
A later sequential rerun can skip comments already found on the destinations each integration checks.

## Duplicate checks follow publication destinations

Both integrations use hidden fingerprints that omit commit SHAs from feedback identity.
Summary identity also ignores model, version, usage, cost, and iteration changes.
The difference is where each publisher searches for those fingerprints.

GitHub checks PR conversation and review comments, which are where it publishes feedback.
It reads native commit comments for review context but does not consult them for publication deduplication.
GitLab also publishes native commit discussions, so it checks MR discussions and native discussions on every current MR commit in the target project.
Checking every current commit lets it find an earlier publication even when an item's target changes within the MR.

After a rebase, GitHub can still find matching fingerprints on the PR.
GitLab can find matching MR notes, but native discussions on commits no longer in the MR are outside its search, so those older comments may not prevent a repeated publication.
Neither integration edits or deletes existing comments, and neither has a lock between simultaneous publishers.

## Rendering for the destination

Both renderers use the same result sections, findings, counts, and usage data, while generating links for their respective repository URL formats.
GitHub links use paths such as `/blob/<commit>/<file>`; GitLab links include `/-/blob/<commit>/<file>`.

GitLab also recognizes [reference syntax](https://docs.gitlab.com/user/markdown/#gitlab-specific-references) and slash commands in comment text; its [quick actions](https://docs.gitlab.com/user/project/quick_actions/) can change an issue or merge request when submitted in a comment.
The GitLab renderer inserts invisible separators into mentions and reference prefixes such as `@all` and `!123`, and into an initial quick-action slash, so generated review text remains text.
The GitHub renderer escapes Markdown and HTML and breaks `@` mentions using inline code.
These transformations are implemented in the [shared hosted renderer](https://github.com/sgkim126/peer/blob/main/src/render/hosted.rs) and apply only to rendered output without calling the model.
