# GitHub Actions

The bundled composite action downloads a selected `peer` release, reviews a GitHub pull request, and publishes the results.
The action initializes the repository when necessary with `peer init --repo`, optionally restores the review cache, and exposes separate exit codes and output paths for review and publication.
It currently runs only on a Linux x86-64 runner.
The runner must have GitHub CLI (`gh`) installed and available on `PATH` before invoking the action.
The action checks `gh --version` during setup and fails if `gh` is unavailable; it does not install `gh`.

The following workflow uses `peer` 0.16.0 to load the pull request's commits, title, body, and discussions with `peer review --github`, then publish the review with `peer render --github`.

```yaml
name: Peer review

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          fetch-depth: 0

      - id: peer
        uses: sgkim126/peer/.github/actions/peer-review@main
        with:
          version: "0.16.0"
          provider: mistral
          pr-number: ${{ github.event.pull_request.number }}
          repo: ${{ github.repository }}
        env:
          GITHUB_TOKEN: ${{ github.token }}
          MISTRAL_API_KEY: ${{ secrets.MISTRAL_API_KEY }}

      - name: Fail when review or publication is unsuccessful
        if: always() && (steps.peer.outputs.review-exit-code != '0' || steps.peer.outputs.render-exit-code != '0')
        run: exit 1
```

The action records the exit codes from `peer review` and `peer render` without failing solely because either command returns a non-zero status.
After the review command returns, the action records its output file path and attempts publication even if the review failed.
Valid review JSON can include completed stages alongside failed or incomplete stages, allowing those results and their status to be published.
Empty or invalid JSON causes publication to fail.
The workflow's final step checks both exit codes and fails the job if either command was unsuccessful.
Setup or input validation failures still fail the action and can leave outputs unset.
The action exposes `review-exit-code`, `render-exit-code`, `review-json-path`, `review-stderr-path`, `render-stdout-path`, and `render-stderr-path`.
Reading a pull request requires credentials with read access, and publishing requires write permission.
The example supplies these credentials through `GITHUB_TOKEN`; current `peer` releases delegate authentication to `gh`.
The action also requires the selected provider's credentials and the pull request's commits and history in the local checkout.

See [`.github/actions/peer-review/action.yml`](https://github.com/sgkim126/peer/blob/main/.github/actions/peer-review/action.yml) for the complete input and output reference.
The manually dispatched workflow in [`.github/workflows/peer-review-dispatch.yml`](https://github.com/sgkim126/peer/blob/main/.github/workflows/peer-review-dispatch.yml) records status and publication results in the Actions job summary and publishes the review with `peer render --github`.

For review exit codes, see [Output and exit status](https://github.com/sgkim126/peer/wiki/Output-and-Exit-Status#exit-status).
For CLI-based PR input and publication, see [GitHub pull requests](https://github.com/sgkim126/peer/wiki/GitHub-Pull-Requests).
