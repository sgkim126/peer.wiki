# Development

## Requirements

| Tool | Required version | Purpose |
| --- | --- | --- |
| Rust and Cargo | 1.96.0 or later | Build and check the Rust code. |
| Node.js | 22.19.0 or later | Run Pi and the TypeScript tests invoked by `cargo test`. |
| Git | 2.30.0 or later | Run repository operations and tests that create Git repositories. |
| GitHub CLI (`gh`) | Available on `PATH` when using `--github` | Initialize GitHub configuration, read pull requests, and publish reviews. |
| GitLab CLI (`glab`) | Available on `PATH` when using `--gitlab` | Initialize GitLab configuration, read merge requests, and publish reviews. |

See the [README requirements and installation](https://github.com/sgkim126/peer/blob/main/README.md#requirements-and-installation) for runtime requirements and installation instructions.
Remote review input and publication use the corresponding CLI's authentication, even when credentials are supplied through environment variables.
See [GitHub pull requests](https://github.com/sgkim126/peer/wiki/GitHub-Pull-Requests#requirements-and-authentication) and [GitLab merge requests](https://github.com/sgkim126/peer/wiki/GitLab-Merge-Requests#requirements-and-authentication) for setup.

## System Git

`peer` does not bundle Git.
Its [Git command runner](https://github.com/sgkim126/peer/blob/main/src/git/mod.rs) launches the system `git` executable found on `PATH`, including when a release binary is used.

The minimum version is Git 2.30.0 because [revision resolution](https://github.com/sgkim126/peer/blob/main/src/git/commit_hash.rs) uses `git rev-parse --verify --end-of-options <revision>^{commit}`.
The `--end-of-options` flag prevents revision names from being interpreted as command options.
Support for this flag in `rev-parse` was introduced in the [Git 2.30.0 release](https://github.com/git/git/blob/v2.30.0/Documentation/RelNotes/2.30.0.txt).

Use `git --version` to check your installation.
`peer init` currently checks whether Git can run, but does not enforce the version requirement.

## Build from source

To build `peer` from source, run:

```bash
git clone https://github.com/sgkim126/peer.git
cd peer
cargo build --release
```

The resulting executable is available at `target/release/peer`.

## Development checks

Run the test suite, lints, and formatting check before submitting a change.

```bash
cargo test
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
```

## Diagnostic logging

`peer` writes warnings and errors to stderr by default.
Set `RUST_LOG=peer=debug` to include diagnostic messages from `peer`:

```bash
RUST_LOG=peer=debug peer review main..HEAD > review.json 2> peer-debug.log
```

The JSON result is written to `review.json`, while diagnostics are captured in `peer-debug.log`.
For detailed cache, stage, and Pi RPC activity, use `RUST_LOG=peer=trace`.
