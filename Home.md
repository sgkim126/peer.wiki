# peer wiki

`peer` is an LLM-based code review CLI built primarily for solo development.
Its primary purpose is to use code review to preserve development context that would otherwise go unrecorded and be lost.
Reviews surface the intent, constraints, rationale, and tradeoffs behind a change so developers can record them for future development and maintenance.

These guides cover review workflows, configuration, GitHub and GitLab integration, and maintenance.

## Get started

- [Project overview](https://github.com/sgkim126/peer)
- [Requirements and installation](https://github.com/sgkim126/peer/blob/main/README.md#requirements-and-installation)
- [Quick start](https://github.com/sgkim126/peer/blob/main/README.md#quick-start)

## Review guides

- [Reviewing changes](https://github.com/sgkim126/peer/wiki/Reviewing-Changes): Review stages, supported targets, review context, and answering questions.
- [Configuration](https://github.com/sgkim126/peer/wiki/Configuration): Providers, authentication, defaults, and per-review overrides.
- [GitHub pull requests](https://github.com/sgkim126/peer/wiki/GitHub-Pull-Requests): Load PR context and publish review comments.
- [GitLab merge requests](https://github.com/sgkim126/peer/wiki/GitLab-Merge-Requests): Load MR context and publish review comments.
- [GitHub and GitLab differences](https://github.com/sgkim126/peer/wiki/GitHub-and-GitLab-Differences): Compare service APIs and how they affect review input, comment placement, and publication behavior.
- [Output and exit status](https://github.com/sgkim126/peer/wiki/Output-and-Exit-Status): Render JSON results and interpret review exit codes.
- [GitHub Actions](https://github.com/sgkim126/peer/wiki/GitHub-Actions): Automate reviews with the bundled action.

## Operations and development

- [Why peer uses Pi](https://github.com/sgkim126/peer/wiki/Why-Pi): Why `peer` became a dedicated review tool, adopted Pi, and retained its Rust tools.
- [Privacy and cost](https://github.com/sgkim126/peer/wiki/Privacy-and-Cost): Understand model inputs, usage records, and estimated costs.
- [Cache management](https://github.com/sgkim126/peer/wiki/Cache-Management): Reuse results, resume stages, and prune cached data.
- [Development](https://github.com/sgkim126/peer/wiki/Development): Build from source and run development checks.
