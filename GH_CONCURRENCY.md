# GitHub Actions Concurrency

## Overview

Concurrency controls ensure that only one workflow run or job using the same concurrency group runs at a time. When a new run is triggered, it either **queues** behind the current one or **cancels** it, depending on configuration.

---

## Syntax

```yaml
concurrency:
  group: <string>              # required — defines the mutual exclusion key
  cancel-in-progress: <bool>   # optional — default: false
```

- **`group`** — A string expression. All runs/jobs with the same evaluated group value share a lock. **Groups are scoped to the repository** — two different repositories using the same group name will not block each other.
- **`cancel-in-progress`** — When `true`, a new run cancels the currently running one. When `false` (default), the new run waits in a queue.

Concurrency can be defined at two levels:
- **Workflow level** — applies to the entire workflow run
- **Job level** — applies only to that specific job

---

## Behavior

| Scenario | `cancel-in-progress: false` | `cancel-in-progress: true` |
|---|---|---|
| New run, same group | New run is **queued** (waits) | Running run is **cancelled**, new one starts |
| New run, different group | Runs **in parallel** | Runs **in parallel** |
| 3rd run arrives while one is running and one is pending | Pending run is **replaced** by the 3rd, running continues | Running is **cancelled**, pending is **replaced** by the 3rd, 3rd starts |

> **Note:** Only one run can be pending per group. If a 3rd run arrives, it replaces the pending run (the pending run is cancelled).

---

## Examples

### 1. Cancel stale CI runs on pull requests

When a developer pushes new commits to a PR, cancel any still-running CI for that PR.

```yaml
name: CI

on:
  pull_request:

concurrency:
  group: ci-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

- Push commit A → CI starts
- Push commit B before A finishes → CI for commit A is cancelled, CI for B starts

---

### 2. Serialize deployments per environment

Deployments should never overlap for the same environment, but different environments can deploy in parallel.

```yaml
name: Deploy

on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: ['dev', 'staging', 'production']

jobs:
  deploy:
    runs-on: ubuntu-latest
    concurrency:
      group: deploy-${{ inputs.environment }}
      cancel-in-progress: false
    steps:
      - run: echo "Deploying to ${{ inputs.environment }}"
```

- Trigger deploy to `dev` → starts immediately
- Trigger another deploy to `dev` → queued until the first finishes
- Trigger deploy to `staging` → runs in parallel (different group)

---

### 3. One run per branch

Prevent multiple CI runs on the same branch from overlapping.

```yaml
name: CI

on:
  push:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make build
```

- `github.ref` evaluates to e.g. `refs/heads/feature-x`
- Two pushes to `feature-x` → first is cancelled
- A push to `main` and `feature-x` → both run (different groups)

---

### 4. Global lock — one run at a time

Only one release workflow can run at a time, regardless of branch or input.

```yaml
name: Release

on:
  workflow_dispatch:

concurrency:
  group: release
  cancel-in-progress: false

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Releasing..."
```

- All runs share the static group `release`
- Second trigger queues until the first completes

---

### 5. Workflow-level vs job-level concurrency

You can mix both. Workflow-level gates the entire run; job-level gates individual jobs.

```yaml
name: Build and Deploy

on:
  push:
    branches: [main]

# Cancel stale runs on the same branch
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make build

  deploy:
    needs: build
    runs-on: ubuntu-latest
    # Deploy must never overlap — queue instead of cancel
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - run: echo "Deploying to production"
```

- The `build` job follows the workflow-level concurrency (cancel stale)
- The `deploy` job has its own stricter concurrency (queue, never cancel)

---

### 6. Handling PRs and pushes with a single workflow

A common pattern when the same workflow triggers on both `push` and `pull_request`:

```yaml
on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.sha }}
  cancel-in-progress: true
```

- For PRs: groups by PR number → pushes to the same PR cancel previous runs
- For pushes to `main`: groups by commit SHA → each push runs independently (since each SHA is unique)

> Use `github.ref` instead of `github.sha` if you want pushes to the same branch to cancel each other.

---

## Common Pitfalls

1. **Empty group string** — If the group expression evaluates to `""`, GitHub will **raise an error** and the workflow will fail. This can happen with expressions like `${{ github.event.pull_request.number }}` on a `push` event (where there is no PR number). Use a fallback: `${{ github.event.pull_request.number || github.ref }}`.

2. **Group name collisions** — Groups are scoped to the **repository**. Two different workflows with `group: deploy` will block each other. Use `${{ github.workflow }}` in the group name to namespace per workflow.

3. **Pending run replacement** — Only one run can be pending per group. A 3rd run replaces (cancels) the pending one, not the running one. This means intermediate runs can be skipped entirely.

4. **`cancel-in-progress` only affects running jobs** — It does not cancel other pending runs. The pending slot is always replaced by the newest arrival.

5. **`github.ref` format** — The value includes the full ref path (e.g., `refs/heads/main`, `refs/pull/42/merge`). Two workflows using different ref formats won't share a group even if they target the same branch.