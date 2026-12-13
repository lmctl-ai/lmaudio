# Build and test

Run the host-flag spelling gate from the repository root. The public workflow also checks README targets and typechecks examples with the compiler and released host setup declared in the workflow.

```sh
python3 scripts/check-host-flag-spelling.py
```

The spelling gate and the workflow's Python README target check passed locally. The latter uses `GITHUB_REPOSITORY=lmctl-ai/lmaudio` to identify this repository's raw autorun URLs. [Public CI](../.github/workflows/public-ci.yml) runs on manual dispatch.

CI pins `@lmctl-ai/lmctl@0.2.420`, which has no `run_lmcode`, so its typecheck step is expected to fail on the current examples. Check with a newer compiler and the lmaudio and lmplot hosts. With host and schema setup available, use `lmscript --check examples/fm_bell_spectrum.lms` from the repository root for a single typecheck. To render the example, run `lmscript /absolute/path/to/lmaudio/examples/fm_bell_spectrum.lms` from an empty directory. The [example catalog](../examples/README.md) also provides autorun commands. See [status and next steps](status-and-next.md) for the limits of local verification.
