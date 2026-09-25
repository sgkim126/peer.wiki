# Reviewing changes

## Run a review

Run `peer init` from the root of the Git repository that you want to review.
The command adds a `.peer` directory and its configuration to the repository.

Set the API key expected by the default provider, then review a commit or a commit range:

```bash
peer init
export MISTRAL_API_KEY="..."
peer review main..HEAD
```

A single revision such as `HEAD` reviews one commit.
A two-dot range such as `main..HEAD` reviews the complete change before reviewing each commit for quality and security problems.
Three-dot ranges are not supported.
Review targets must not contain merge commits.
The default configuration accepts at most ten commits in one review.

The code under review comes from the selected commits.
Staged changes, unstaged changes, and untracked files are not included, so commit the changes you want reviewed before running `peer review`.
Files passed through `--body-file` and `--comments-file` are read separately as review context and do not need to be committed.

## Review stages

Reviews use four stage types:

- `review_context` builds a source-backed statement of the documented objective and expected behavior.
It blocks only when missing or contradictory information makes a defensible review impossible.

- `knowledge` reviews the whole change for important decisions that are visible in the implementation but not explained in the supplied context.
It asks evidence-backed questions that only the author can answer and makes structural recommendations when the evidence is conclusive without additional intent.

- `quality` reviews each commit for non-security correctness, reliability, maintainability, and design problems that require contextual judgment.

- `security` reviews each commit for vulnerabilities with a credible attacker-controlled path, sensitive operation, and impact.

The knowledge stage considers pull-request scope, commit sequence, atomicity, and message-to-diff intent as complementary ways to find missing context.
It first searches the supplied discussion, repository documentation, and directly relevant code, and does not ask questions whose answers are already available.
There is no fixed question limit; every reported question must independently preserve information that matters to future review, operation, or maintenance.

`peer review` runs `review_context`, then `knowledge`, then `quality` for every commit, and finally `security` for every commit.
Ordinary knowledge questions do not stop the later bug reviews.
Any stage may instead request blocking clarification when it cannot complete defensibly.
Blocking clarification, execution failure, or iteration exhaustion prevents successful completion.
An incomplete `review_context` or `knowledge` stage stops the pipeline.
A blocked, failed, or exhausted per-commit stage does not stop the remaining per-commit stages.

`peer` uses the models and providers supported by Pi.
A review can incorporate its title, body, and existing comment threads so that feedback is grounded in the discussion surrounding the change.
Results can be rendered for a terminal, as JSON or Markdown, or with GitHub or GitLab links.
The rendered result also reports stage status, token usage, and estimated model cost.

## Review limitations

Review feedback is nondeterministic and can be incomplete, so it does not replace human judgment or dedicated verification tools.

## Supply review context

The title, body, and existing discussion explain why a change exists and which constraints shaped it.
Passing that information lets the first stage establish the documented objective and expected behavior, and lets the knowledge stage avoid asking questions that have already been answered.
Missing metadata is not an error by itself.
The context stage requests blocking clarification only when the available sources are missing or contradictory enough that the review has no defensible basis.

Use `--title` for the review title, `--body-file` for a file containing the description, and `--comments-file` for a JSON file containing comment threads.

To supply context directly:

```bash
peer review main..HEAD \
  --title "Add cache pruning support" \
  --body-file /tmp/review-body.md \
  --comments-file /tmp/review-comments.json
```

The comments file contains an array of threads.
Every thread contains comments and may identify a commit and source location.

```json
[
  {
    "commit": "abc1234",
    "location": {
      "path": "src/cache/mod.rs",
      "line": 42
    },
    "comments": [
      {
        "author": "alice",
        "body": "Should old cache versions be removed automatically?"
      },
      {
        "author": "bob",
        "body": "No. Keep old cache versions on disk until peer prune is run."
      }
    ]
  }
]
```

The `commit` and `location` fields are optional.
Each comment must contain an `author` and a `body`.

To load a pull request's or merge request's commits and context directly, see [GitHub pull requests](https://github.com/sgkim126/peer/wiki/GitHub-Pull-Requests) or [GitLab merge requests](https://github.com/sgkim126/peer/wiki/GitLab-Merge-Requests).

## Answer knowledge questions

Knowledge questions are normal successful review feedback.
When using `--github`, answer one by adding the answer to a human-authored pull-request comment or to the pull-request description, then run the review again with `--github` to load the updated discussion.
When using `--gitlab`, add the answer to the merge-request description or a human-authored discussion comment, then rerun the review with `--gitlab`.
The comment may optionally quote the question for context, but it must contain the answer.
For a local review target, update the files passed through `--body-file` or `--comments-file` and supply them again on the next run.
The knowledge stage is instructed to use answers in the supplied context rather than ask questions that have already been answered.

## Resolve blocking clarification

Blocking clarification questions and their reasons appear in the failed stage's details.
`peer review` exits with a non-zero status and does not wait for an interactive answer.
When using `--github`, add the missing information to the pull-request description or a human-authored comment, then rerun the same review command.
When using `--gitlab`, add the missing information to the merge-request description or a human-authored discussion comment, then rerun the same review command.
For a local review target, add the information to the files supplied through `--body-file` or `--comments-file`, then rerun the review with those files.
