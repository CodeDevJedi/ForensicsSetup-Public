# Quickstart

## Goal

Bootstrap the framework, verify the environment, attach or create a case, and
run a small smoke pass.

## Steps

```powershell
.\build-prepare-install\bootstrap_environment.ps1
.\build-prepare-install\install_prerequisites.ps1
.\build-prepare-install\normalize_and_install_tools.ps1
.\build-prepare-install\check_environment.ps1
.\scripts\case_management\new_case.ps1 -CaseName "case-001"
.\run_all.ps1 -OnlyStages case_summary,case_notes,case_narrative
```

## Notes

- Do not store secrets in the repository
- Provide credentials via environment variables or secure input
