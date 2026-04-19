# Support and Release Operations

## Support model

- Use the helper pages in `docs/scripts/` for stage-specific guidance.
- Use `docs/RELEASE_SMOKE_TEST.md` before cutting or accepting a release
  candidate.
- Use `scripts\\release\\run_stable_runtime_regression.ps1` for the operator-side
  confidence pass before accepting a release.

## Rollback guidance

- Revert to the last known-good tagged version or commit for framework code.
- Do not delete case workspaces as part of a code rollback.
- Re-run only the affected stages after rollback, not the full case pipeline by
  default.

## Uninstall guidance

- Remove or archive the framework code separately from case data.
- Preserve DFIR config and case-analysis roots until retention requirements are met.
