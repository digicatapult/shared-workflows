# Secret scanning

## Using [scan-secrets.yml](../.github/workflows/scan-secrets.yml) in callers

### Explicit permissions

This call invokes the TruffleHog action, scanning for exposed secrets. By default TruffleHog scans a pull request's commits, the commits of a push, or the full history on `workflow_dispatch` and `schedule`. Its results are printed, rather than uploaded.

```yaml
jobs:
  scan-secrets:
    uses: digicatapult/shared-workflows/.github/workflows/scan-secrets.yml@main
    permissions:
      contents: read
```
