# Privacy and cost

## Model input

`peer` sends the reviewed code and any supplied review context to the selected model provider.
Do not review material that the provider is not permitted to receive, and make sure commits submitted for review do not contain passwords, API tokens, or other secrets that must not be disclosed.

The selected model receives the review metadata, commit messages, changed-file summaries, and diffs needed by the review stages.
During a stage it may also request repository content through the configured read-only tools.
Avoid supplying secrets or other material that should not be sent to the model provider.

See [Reviewing changes](https://github.com/sgkim126/peer/wiki/Reviewing-Changes) for the review stages and context inputs.

## Usage format

Review JSON represents each stage's `usage` and the final result's `usage` as arrays, with one entry per provider and model.
Each entry includes `provider`, `model`, `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_write_tokens`, and `cost_usd`.
The final array combines stage and shared context usage by provider and model.
Terminal, Markdown, GitHub, and GitLab output show the same models and their usage.
`peer render` accepts this array format; the previous object format is no longer supported.

## Cost estimates

The reported cost comes from the usage information returned by Pi and remains an estimate.
Actual billing may differ.
Usage and cost describe the work recorded to produce the result, including completed results loaded from cache and earlier attempts in the same resumed Pi session.
Each model's reported cost is preserved without recalculating prices.
If Pi usage cannot be read, usage remains zero or unavailable.

See [Cache management](https://github.com/sgkim126/peer/wiki/Cache-Management) for cached results and resumed sessions.
