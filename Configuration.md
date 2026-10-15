# Configuration

## Providers and authentication

`peer` uses the providers and authentication methods supported by Pi.
Common API-key providers include:

| Provider | API key environment variable |
| --- | --- |
| Mistral | `MISTRAL_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| Anthropic | `ANTHROPIC_API_KEY` |
| Gemini | `GEMINI_API_KEY` |

See [Pi's provider documentation](https://github.com/earendil-works/pi/blob/v0.85.1/packages/coding-agent/docs/providers.md) for the complete list of supported providers and authentication methods.

### Pi authentication and custom models

`peer` starts Pi with `PI_CODING_AGENT_DIR` set to `.peer/cache/<major>.<minor>/pi-agent/` within the project.
Pi reads `auth.json` and `models.json` from that directory, so login credentials and custom models in the usual `~/.pi/agent/` directory are not automatically shared with `peer`.
For API-key authentication, you can set the provider's environment variable listed above before running `peer review`.

To use Pi's login flow after initializing the project with `peer init`, run Pi from the repository root with the same agent directory.
Enter `/login` in Pi and select the provider.
This example is for `peer` 1.1.x; replace `1.1` with the major and minor version reported by `peer --version`:

```bash
PI_CODING_AGENT_DIR="$PWD/.peer/cache/1.1/pi-agent" pi
```

Pi saves the credentials in that directory's `auth.json`.
To configure custom providers or models, place `models.json` in the same directory using the format in [Pi's model documentation](https://github.com/earendil-works/pi/blob/v0.85.1/packages/coding-agent/docs/models.md).

`peer prune --all` removes this directory, including saved credentials and custom model settings.
A major or minor version change uses a different directory, so log in again and configure custom models there as needed.
See [Cache management](https://github.com/sgkim126/peer/wiki/Cache-Management) for cache reuse and pruning.

## Initialize configuration

Run `peer init` from the repository root to create the default configuration at `.peer/config.toml`.
Pass `--provider` or `--model` to set `llm.default_provider` or `llm.default_model` in the generated configuration.
Use `--repo` to set the repository for the selected service; it sets `github.repo` by default.
These options can be used independently; omitted options keep the defaults.

```bash
peer init --provider openai --model gpt-5.6-terra --repo owner/repository
```

To select GitHub explicitly or configure GitLab instead, use one of these initialization commands:

```bash
peer init --github --repo owner/repository
peer init --gitlab --repo group/subgroup/project
```

`--github` sets `github.repo`, while `--gitlab` sets `gitlab.repo` and supports nested subgroup paths.
Each selector requires `--repo`, and they cannot be used together.
An explicit `--github` requires GitHub CLI (`gh`) on `PATH`; `--gitlab` requires GitLab CLI (`glab`).
Initialization checks CLI availability without requiring authentication; `peer init --repo` alone does not require either CLI.
Only the selected service's repository is set; without `--repo`, both repository settings remain unset.
`peer init` refuses to overwrite an existing `.peer` directory, so edit `.peer/config.toml` directly for an already initialized repository.

The configuration selects the default provider and model and limits the number of commits and model iterations.
Set `max_iterations` in `[stages.review_context]`, `[stages.knowledge]`, `[stages.quality]`, or `[stages.security]` to override the iteration limit for that stage.
Stages without an explicit limit use `llm.max_iterations`.

An iteration is a model turn, and each stage attempt gets its own iteration budget.
Resuming a stage starts a new budget while retaining the previous conversation.
The final allowed turn exposes only the tools for submitting a result or requesting clarification.
With `max_iterations = 1`, those are the only tools available throughout the attempt, so the model cannot request additional repository content through the read tools.

## Override review defaults

Use `--provider` or `--model` to override the configured defaults for one review.
Each option is independent.
Changing the provider keeps the configured model unless `--model` is also supplied.

```bash
peer review main..HEAD --provider openai --model gpt-5.6-terra
peer review main..HEAD --provider anthropic --model claude-sonnet-5
```

See [`resources/default_config.toml`](https://github.com/sgkim126/peer/blob/main/resources/default_config.toml) for every configuration field.
For repository selection and authentication, see [GitHub pull requests](https://github.com/sgkim126/peer/wiki/GitHub-Pull-Requests) or [GitLab merge requests](https://github.com/sgkim126/peer/wiki/GitLab-Merge-Requests).
