# Restore Java Sonar analysis and resolve findings

## Prerequisites

The failure was checked against the latest main workflow and Sonar findings. No credentials are included in this report.

## Steps to reproduce

Run the main Sonar workflow with the previous repository secret.

## Expected behaviour

Analysis completes and reports the actual source quality gate.

## Actual behaviour

The Sonar scanner fails with HTTP 403 before analysis. The last successful scan reports three code smells and one workflow vulnerability.

## Environment

GitHub Actions and SonarCloud on the repository's main branch.

## Fix

Refresh the existing repository secret. Require HTTPS for traffic API requests and redirects. Remove a redundant return and unused throws declaration, and construct the enum format with a format specifier. Give CI and local scans an exact Git SHA version and wait for the quality gate.

## Compatibility and remaining risks

The command-line interface stays compatible. Hosted scans must confirm the refreshed secret and source findings; no gate is disabled. The project uses the Previous version new-code baseline.
