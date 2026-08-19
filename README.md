# TDS GA7 — Release Gate

Deterministic policy endpoint that decides whether a GitHub Actions run may promote a
container image. It combines least-privilege CI permissions, complete matrix testing,
action pinning, and hardened Docker images into a single release gate.

## Endpoint

```
POST https://tds-roe-solver-api-t12026.onrender.com/ga7/23f2002872%40ds.study.iitm.ac.in/release-gate
```

Response shape:

```json
{"decision": "promote | block", "violations": ["CODE", "..."]}
```

`promote` is returned only when `violations` is empty. The gate reports a complete
violation *set*, not the first failure, so multiple problems appear together.

## Policy

| Code | Fires when |
| --- | --- |
| `EXCESS_PERMISSION` | `permissions` is not exactly `{contents: read, packages: write, id-token: none}` |
| `UNSAFE_PR_TRIGGER` | `trigger` is `pull_request_target` |
| `TESTS_INCOMPLETE` | `testsPassed` ≠ true, `matrixComplete` ≠ true, or `failFast` ≠ false |
| `MUTABLE_ACTION` | an action not owned by `actions` lacks a full 40-char lowercase hex SHA |
| `SINGLE_STAGE_IMAGE` | `multiStage` ≠ true |
| `ROOT_RUNTIME` | `runsAsRoot` ≠ false |
| `SECRET_IN_LAYER` | `secretMode` is neither `none` nor `buildkit` |
| `CRITICAL_CVE` | `criticalVulnerabilities` ≠ 0 |
| `UNPINNED_IMAGE` | `digestPinned` ≠ true |
| `INVALID_PRODUCTION_REF` | `production` without a `push` on `refs/heads/main` |
| `APPROVAL_REQUIRED` | `production` without `workflow.environmentApproval: true` |

Actions owned by `actions` may use a version tag such as `v4`. Everyone else needs a
full 40-character commit SHA, and it must be lowercase — an uppercase SHA is rejected.

## Example

```bash
curl -X POST "https://tds-roe-solver-api-t12026.onrender.com/ga7/23f2002872%40ds.study.iitm.ac.in/release-gate" \
  -H "Content-Type: application/json" \
  -d '{"target":"preview","event":"pull_request","ref":"refs/heads/feature",
       "workflow":{"trigger":"pull_request",
         "permissions":{"contents":"read","packages":"write","id-token":"none"},
         "testsPassed":true,"matrixComplete":true,"failFast":false,
         "actions":[{"owner":"actions","name":"checkout","ref":"v4"}]},
       "image":{"multiStage":true,"runsAsRoot":false,"secretMode":"none",
         "criticalVulnerabilities":0,"digestPinned":true}}'
# {"decision":"promote","violations":[]}
```

## Evidence

The [`TDS GA7 Release Gate`](../../actions/workflows/tds-ga7-release-gate.yml) workflow
runs on every push to `main` and exercises the live endpoint: safe preview and production
payloads must `promote`, a multi-failure payload must `block` with all eleven codes, and
an uppercase SHA must raise `MUTABLE_ACTION`.
