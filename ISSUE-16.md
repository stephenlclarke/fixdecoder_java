# Resolve remaining Sonar findings

## Prerequisites

Findings were checked against the restored main analysis. No credentials are included.

## Steps to reproduce

Run the full SonarCloud main analysis.

## Expected behaviour

No unresolved source or workflow findings.

## Actual behaviour

The restored main analysis reports githubactions:S8541 because pip can execute source-build setup scripts.

## Environment

GitHub Actions and SonarCloud on main.

## Fix

Require binary wheels for the pinned yamllint install and its dependencies.

## Compatibility and remaining risks

No CLI or public API changes. Hosted checks will confirm the findings clear.
