# Cache management

## Stored results

`peer review` stores completed stage reports under `.peer/cache`.
The cache avoids repeating model work when the relevant inputs have not changed.
Cached results with an incompatible format are regenerated.

## Version compatibility

The cache is separated by `peer`'s major and minor version under `.peer/cache/<major>.<minor>/`.
When the minor version updates, cached results and resumable sessions from the previous version are not reused.

Patch releases within the same major and minor version share a cache directory.
For example, `1.1.0` and `1.1.1` both use `.peer/cache/1.1/`.

## Directory structure

Directories and files are created as needed.
The layout below uses placeholders for the version, stage, and hashes:

```text
.peer/cache/
└── <major>.<minor>/
    ├── typed-stage-<stage>/
    │   └── <prefix>/
    │       └── <params-hash>.json
    ├── pi-session-typed-stage-<stage>/
    │   └── <prefix>/
    │       └── <params-hash>.json
    ├── pi-sessions/
    │   └── <session-file>.jsonl
    ├── pi-runtime/
    │   └── <asset-digest>/
    │       ├── extension/
    │       └── tool-contract-v2.json
    └── pi-agent/
```

`<stage>` is `review_context`, `knowledge`, `quality`, or `security`.
`<params-hash>` is a 64-character BLAKE3 hash of the serialized stage parameters, including the stage, target, expected commits, and request contents.
`<prefix>` is the first two characters of that hash, used to distribute files across subdirectories.

| Directory | Contents |
| --- | --- |
| `typed-stage-<stage>/` | Completed stage reports, iteration counts, and original provider/model usage and costs. |
| `pi-session-typed-stage-<stage>/` | Session records containing the status, session ID, and path to the corresponding Pi conversation file relative to the version directory. These records are used to find resumable sessions. |
| `pi-sessions/` | Conversation history files managed by Pi, used for resuming work and reading recorded usage. Pi determines the `.jsonl` filenames. |
| `pi-runtime/<asset-digest>/` | Copies of the bundled Pi extension and tool contract. The digest is derived from their paths and contents, so changed assets use a different directory. |
| `pi-agent/` | Pi agent state for this project and cache version, selected through `PI_CODING_AGENT_DIR`. |

Completed reports and session records use separate directories even when their parameter hashes match.
The conversation itself is stored under `pi-sessions/`, rather than in the session record JSON.

## Resuming a review

If a stage exhausts its iteration budget or stops because of a Pi RPC error, `peer` records the session so it can resume when the same stage runs again with the same inputs.
Resumed usage includes all attempts and models recorded in that session.
A new session reports only its own usage and cost.
Other completed stage reports reused from cache retain their original usage and cost.
Pass `--no-resume` to `peer review` to ignore resumable checkpoints for that run.
Completed stage reports remain eligible for reuse with `--no-resume`.

See [Privacy and cost](https://github.com/sgkim126/peer/wiki/Privacy-and-Cost) for usage accounting and cost estimates.

## Changing models and iteration limits

The provider, model, and `max_iterations` are excluded from result and session cache keys.
`peer` can reuse completed reports after these settings change, as long as the review inputs match.
A resumable session can continue with the newly selected model, and its usage includes the models used in earlier attempts.

To rerun every stage from scratch, run `peer prune --all` before reviewing again.
This also deletes any Pi authentication and custom-model settings stored under `pi-agent/`.
If you use those settings, restore them before the next review as described in [Pi authentication and custom models](https://github.com/sgkim126/peer/wiki/Configuration#pi-authentication-and-custom-models).

## Pruning cache data

`peer` does not automatically delete cache directories after a version change.

`peer prune` removes cache directories whose `major.minor` version is older than the running `peer`'s `major.minor` version, while preserving directories for the current and newer versions.
For example, when running `1.1.0`, it removes `.peer/cache/1.0/` and preserves `.peer/cache/1.1/`.

`peer prune --all` removes every entry under `.peer/cache`, including the current version's completed results, session records, conversation history, runtime assets, and Pi agent state.
The `.peer/cache` directory itself remains.
