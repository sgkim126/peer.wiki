# Output and exit status

## Render review output

`peer review` writes its review result as JSON to standard output.
Pipe that document to `peer render` to produce a human-readable format; terminal output is the renderer's default unless `--github` or `--gitlab` is supplied.

```bash
peer review main..HEAD
peer review main..HEAD | peer render --format markdown
peer review main..HEAD | peer render --format github --repo owner/repository
```

To save a review and render the same result in several formats:

```bash
peer review main..HEAD > review.json
peer render < review.json
peer render --format markdown < review.json > review.md
peer render --format github --repo owner/repository < review.json > review-github.md
```

Rendering saved JSON does not rerun the review or call a model.

The GitHub format uses `--repo` or, when omitted, `github.repo` from `.peer/config.toml` to link feedback to repository files.
The GitLab format uses `--repo` or, when omitted, `gitlab.repo` from `.peer/config.toml` to link feedback to files on GitLab.com.
The flag takes precedence, just as it does for `peer review --github` and `peer review --gitlab`.
Rendering with an explicit `--repo` does not read project configuration.
The terminal and Markdown formats do not read configuration and reject `--repo`.

To publish the rendered review as pull request comments, see [GitHub pull requests](https://github.com/sgkim126/peer/wiki/GitHub-Pull-Requests#publish-a-review).
To publish it as merge request discussions and a summary note, see [GitLab merge requests](https://github.com/sgkim126/peer/wiki/GitLab-Merge-Requests#publish-a-review).

## Review results

Questions, structural recommendations, and quality or security findings appear in separate `Review questions`, `Structural recommendations`, and `Review findings` sections.
Each entry is tagged with its kind, such as `question/rationale`, `recommendation/split_commit`, or `finding/high`.
Stage details report status, summary, token usage, and estimated model cost without repeating those results.

JSON output stores the same result types in separate top-level `questions`, `recommendations`, and `findings` arrays.

## Exit status

`peer review` exits with status `0` when every planned stage completes without an execution error, even when questions, structural recommendations, or bug findings are reported.
It exits with a non-zero status when a stage needs clarification, fails, exhausts its allowed iterations, or the review cannot be completed or rendered.
CI jobs should use this status to decide whether the review succeeded.

When a stage is blocked, fails, or exhausts its iterations, the JSON result includes the stage status and any feedback from completed stages.
Errors before the stages run, such as invalid configuration or an invalid review target, can prevent JSON output entirely.

`peer render` exits with status `0` when rendering or publishing succeeds, even if the input describes an incomplete review.
In Bash, enable `pipefail` so a failed review also makes a pipeline fail:

```bash
set -o pipefail
peer review main..HEAD | peer render --format markdown
```

For the usage array format and cost accounting, see [Privacy and cost](https://github.com/sgkim126/peer/wiki/Privacy-and-Cost).
