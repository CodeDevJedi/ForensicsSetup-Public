# DFIR Modular Framework

Creator: John Clements

## Purpose

The DFIR Modular Framework is a vendor-neutral forensic workflow framework for
taking case data from raw evidence through:

- extraction
- evidence preparation
- timeline generation
- Windows and Linux detection
- focused extraction
- cross-source correlation
- graph export
- dashboarding
- case notes and case narrative outputs
- formal reporting and report-pack export

The core framework is intentionally generic and reusable. A future Magnet One
or other vendor-specific upload layer can sit beside it, but must stay separate
from the framework itself.

## Current architecture

The framework is modular:

- each script should remain runnable on its own
- the preferred orchestration entry point is the root
  [`run_all.ps1`](./run_all.ps1)
- evidence traceability is preserved by keeping the original evidence location
  while Stage 0 extracts working content into the configured analysis area

The framework now includes a case-management and case-workspace layer under the
configured analysis root. The current release target is `CaseOnly` operation
for active cases.

## Solution layout

```text
ForensicsSetup/
|-- run_all.ps1
|-- README.md
|-- SOP.md
|-- build-prepare-install/
|-- scripts/
|   |-- common/
|   |-- stages/
|   |-- extract/
|   |-- correlation/
|   |-- reporting/
|   |-- case_management/
|   `-- compatibility wrappers
|-- custom parsers/
|-- docs/
|   |-- FRAMEWORK_LAYOUT.md
|   `-- scripts/
`-- wordlists/
```

## Folder roles

- [`build-prepare-install`](./build-prepare-install)
  Environment bootstrap, prerequisite install, tool normalisation, and checks.
- [`scripts\\stages`](./scripts/stages)
  Stage-based workflow execution.
- [`scripts\\extract`](./scripts/extract)
  Focused extraction of suspicious behaviour and investigation pivots.
- [`scripts\\correlation`](./scripts/correlation)
  Cross-source correlation logic.
- [`scripts\\reporting`](./scripts/reporting)
  Dashboards, notes, narrative, reports, and publication-oriented outputs.
- [`scripts\\case_management`](./scripts/case_management)
  Active-case selection, workspace alignment, and case note management.
- [`custom parsers`](./custom%20parsers)
  Parser implementations that feed the framework, including Linux, remote
  access, credential access, lateral movement, exfiltration, insider threat,
  JWrapper, CrushFTP, and cross-parser correlation.
- [`docs`](./docs)
  Layout notes, public release guidance, and helper pages for scripts.
- [`wordlists`](./wordlists)
  Reusable forensic wordlists kept generic and investigation-led.

## Environment model

Workstation-specific paths should be stored only in the bootstrap-created config
under the operator-selected config root, for example:

- `<configured config root>\\forensic_env_config.json`

Bootstrap also sets environment variables such as:

- `FORENSIC_ENV_CONFIG`
- `DFIR_ANALYSIS_ROOT`
- `DFIR_TOOLS_ROOT`
- active-case variables when case-management scripts are used

Preferred environment preparation order:

1. [`bootstrap_environment.ps1`](./build-prepare-install/bootstrap_environment.ps1)
2. [`install_prerequisites.ps1`](./build-prepare-install/install_prerequisites.ps1)
3. [`normalize_and_install_tools.ps1`](./build-prepare-install/normalize_and_install_tools.ps1)
4. [`check_environment.ps1`](./build-prepare-install/check_environment.ps1)

Notable environment behaviours already built into the framework:

- WSL Plaso path preference for venv-based `log2timeline` and `psort`
- Docker-backed LogonTracer support with explicit Neo4j parameters
- Timesketch preparation and ingest stages
- Windows Python-backed parser wrappers for the stage 3 parser family

## Current framework coverage

The framework currently includes:

- Stage 0 case extraction into the analysis working area
- Stage 1 evidence preparation
- Plaso timeline generation in WSL
- LogonTracer prepare and ingest
- Chainsaw hunting
- Hayabusa analysis
- remote access parser
- CrushFTP parser
- credential access parser
- Linux log analysis
- lateral movement parser
- exfiltration parser
- insider threat parser
- cross-parser stage 3 correlation
- suspicious Windows logon extraction
- suspicious Linux logon extraction
- suspicious Windows process extraction
- suspicious Linux process extraction
- Linux activity dashboard
- Linux auth graph report
- account spread extraction
- timeline correlation
- IOC extraction
- IOC dashboard
- promoted findings and findings dashboard
- Timesketch prepare and ingest
- Maltego export
- Chainsaw dashboard
- MITRE ATT&CK dashboard
- reporting-layer correlation dashboard
- case summary
- case notes
- case narrative
- report-pack export
- formal forensic report generation
- JWrapper reporting and analysis stages

## Root orchestration

The preferred entry point is the root
[`run_all.ps1`](./run_all.ps1).

## Documentation map

- top-level operating guidance:
  [`SOP.md`](./SOP.md)
- release entry points:
  [`QUICKSTART.md`](./docs/QUICKSTART.md),
  [`HOW_TO_USE.md`](./docs/HOW_TO_USE.md),
  [`RELEASE_SMOKE_TEST.md`](./docs/RELEASE_SMOKE_TEST.md),
  [`TRUSTED_TOOL_STAGING.md`](./docs/TRUSTED_TOOL_STAGING.md),
  [`SECURITY.md`](./SECURITY.md),
  [`KNOWN_ISSUES.md`](./KNOWN_ISSUES.md),
  [`SUPPORT.md`](./SUPPORT.md),
  [`CHANGELOG.md`](./CHANGELOG.md),
  [`validate_release_candidate.ps1`](./scripts/release/validate_release_candidate.ps1),
  [`package_release.ps1`](./scripts/release/package_release.ps1),
  [`run_stable_runtime_regression.ps1`](./scripts/release/run_stable_runtime_regression.ps1),
  [`create_github_release.ps1`](./scripts/release/create_github_release.ps1)

## Design rules

- Keep the framework vendor-neutral.
- Preserve original evidence location for traceability.
- Use local case names and local analysis artefacts, not vendor case IDs.
- Keep scripts individually runnable.
- Prefer root orchestration for full or phased runs.
- Treat ATT&CK mapping as analytical context, not proof by itself.
- Keep publication and upload layers separate from core analysis logic.

## Licence

MIT
