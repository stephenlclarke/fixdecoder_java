# Pull Request

## Summary

Refresh the existing repository secret. Require HTTPS for traffic API requests and redirects. Remove a redundant return and unused throws declaration, and construct the enum format with a format specifier. Give CI and local scans an exact Git SHA version and wait for the quality gate.

## Type Of Change

- [x] Bug fix
- [x] Documentation update
- [x] Maintenance or workflow update

## Motivation And Context

See [ISSUE-ci-health.md](ISSUE-ci-health.md). The Sonar scanner fails with HTTP 403 before analysis. The last successful scan reports three code smells and one workflow vulnerability.

## Testing

- [x] Tested locally: Java 21 Maven verify with coverage passes, including all existing enum alignment, paging validation and worker cleanup tests. Workflow, Markdown and whitespace checks pass.
- [x] Existing regression tests cover the affected behaviour.
- [x] Updated documentation.

Hosted scans and the quality gate will be checked before completion. The repository secret was refreshed without writing its value to source or logs.

## Compatibility and remaining risks

No CLI changes. Hosted authentication and findings need confirmation from the new analysis. The quality gate is retained.

## Contributor Checklist

- [x] Focused change with Conventional Commits.
- [x] Signed commit.
- [x] No credentials or private environment details included.
